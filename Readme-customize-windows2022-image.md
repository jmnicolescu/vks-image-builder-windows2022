<!--
title: "Customizing Windows Kubernetes Node Images for vSphere Kubernetes Service"
description: "Practical guide to extending the vks-image-builder Windows Server 2022 Kubernetes node image with custom software packages — Notepad++, Fluentd, and OpenSSH — using Ansible task files."
author: Julius Nicolescu
date: 2026-03-12
keywords: Kubernetes, VKS, vSphere Kubernetes Service, VMware Cloud Foundation, VCF 9, Kubernetes node image, vks-image-builder, kubernetes-image-builder, Tanzu Kubernetes Cluster
-->

# Customizing Windows Kubernetes Node Images for vSphere Kubernetes Service

*A practical guide to extending the vks-image-builder Windows Server 2022 image with custom software packages using Ansible.*

**Author:** Julius Nicolescu
**Date:** March 2026

---

## Overview

The vks-image-builder tool builds Windows Server 2022 Kubernetes node images for VMware vSphere Kubernetes Service (VKS). Out of the box, the resulting OVA contains the OS, Kubernetes components, and the containerd runtime. This guide explains how to extend that image with additional software — in this case Notepad++, Fluent Package v6.0 (Fluentd), and OpenSSH Server — by adding Ansible task files to the `ansible-windows` role inside the image builder.

The same pattern applies to any software that installs silently from an MSI, EXE, or PowerShell script on Windows.

**Customizations covered in this guide:**

| Customization | Purpose |
|---------------|---------|
| Notepad++ | Text editor for on-node file inspection |
| Fluent Package v6.0 (Fluentd) | Log collection agent for Kubernetes container logs |
| OpenSSH Server | Direct SSH access to Windows nodes for troubleshooting |

---

## Table of Contents

1. [References](#1-references)
2. [The Customization Pattern](#2-the-customization-pattern)
3. [Repository Layout After Customization](#3-repository-layout-after-customization)
4. [Customization: Notepad++](#4-customization-notepad)
5. [Customization: Fluent Package v6.0 (Fluentd)](#5-customization-fluent-package-v60-fluentd)
6. [Customization: OpenSSH Server](#6-customization-openssh-server)
7. [Registering Customizations in main.yml](#7-registering-customizations-in-mainyml)
8. [Build and Verify](#8-build-and-verify)

---

## 1. References

| Resource | Link |
|----------|------|
| vks-image-builder GitHub | https://github.com/vmware/vks-image-builder |
| vks-image-builder Windows docs | https://github.com/vmware/vks-image-builder/blob/main/docs/windows.md |
| Notepad++ releases | https://github.com/notepad-plus-plus/notepad-plus-plus/releases |
| Fluent Package (Fluentd) Windows downloads | https://fluentd.cdn.cncf.io/lts/6/windows/index.html |
| Microsoft OpenSSH for Windows | https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_install_firstuse |

---

## 2. The Customization Pattern

All customizations follow the same three-step pattern:

**Step 1 — Place binary assets on the build host.**
Download any required installer files (MSI, EXE, config files) to a directory inside the image builder repository so they are available to the Ansible controller during the Packer build.

**Step 2 — Write an Ansible task file.**
Create a `tasks/<name>.yml` file inside the `ansible-windows` role. Each task file:
- Copies the installer into the Windows VM using `win_copy`
- Installs silently using `win_shell` with `msiexec.exe /i ... /qn /norestart`
- Verifies the installation with `win_stat` + `fail` — catching silent MSI failures that return exit code 0
- Removes the installer from the image using `win_file` to minimize OVA size

**Step 3 — Import the task file in main.yml.**
Add `- import_tasks: <name>.yml` to `ansible-windows/tasks/main.yml`. Tasks are executed in import order during the Packer build.

### Why this pattern?

- **`/qn` (quiet mode):** Suppresses all installer UI. Any interactive dialog would hang the build indefinitely since Packer runs completely unattended.
- **`/norestart`:** Prevents the installer from requesting a reboot. A reboot mid-build would terminate the WinRM session and fail the entire Packer run.
- **`creates:` guard:** The `args: creates:` parameter tells Ansible to skip the `win_shell` task if the specified path already exists. This makes installs idempotent on re-runs.
- **`win_stat` + `fail`:** Some MSI packages return exit code 0 even when files are not correctly written to disk. Checking for the installed binary independently of the exit code is the most reliable way to confirm the installation actually succeeded.
- **Fail fast:** Catching broken installs at build time is far better than discovering them after a cluster node boots from the image.

---

## 3. Repository Layout After Customization

After adding all three customizations, the relevant portion of the `ansible-windows` directory looks like this:

```
$HOME/vks-image-builder/ansible-windows/
├── files/
│   └── custom/
│       ├── fluentd.conf                      # Fluentd configuration deployed into the image
│       ├── fluent-package-6.0.1-x64.msi     # Fluent Package v6.0 installer
│       └── npp.8.9.1.Installer.x64.msi      # Notepad++ installer
└── tasks/
    ├── main.yml                              # Entry point — imports all task files
    ├── common.yml                            # Built-in: OS baseline configuration
    ├── containerd.yml                        # Built-in: container runtime setup
    ├── registry.yml                          # Built-in: container registry config
    ├── notepadpp.yml                         # Custom: Notepad++ installation
    ├── fluentd.yml                           # Custom: Fluent Package v6.0 installation
    └── ssh-server.yml                        # Custom: OpenSSH Server installation
```

All installer files are placed in `files/custom/`. The `src:` paths in the Ansible `win_copy` tasks are relative to the `ansible-windows/` role root, so a file at `files/custom/foo.msi` is referenced in the task as `src: files/custom/foo.msi`.

---

## 4. Customization: Notepad++

Notepad++ gives operators a capable text editor on the Windows node for viewing log files, editing configuration files, and general on-node debugging — all without needing to transfer tools over SSH.

### 4.1 Download the Notepad++ MSI

Download the x64 MSI installer and place it in the image builder's `files/custom/` directory:

```bash
mkdir -p $HOME/vks-image-builder/ansible-windows/files/custom

curl -L -o $HOME/vks-image-builder/ansible-windows/files/custom/npp.8.9.1.Installer.x64.msi \
    https://github.com/notepad-plus-plus/notepad-plus-plus/releases/download/v8.9.1/npp.8.9.1.Installer.x64.msi

ls -lh $HOME/vks-image-builder/ansible-windows/files/custom/npp.8.9.1.Installer.x64.msi
```

### 4.2 Create the Ansible Task File

Create `$HOME/vks-image-builder/ansible-windows/tasks/notepadpp.yml`:

```yaml
- name: Ensure C:\Temp exists (installer staging directory)
  ansible.windows.win_file:
    path: C:\Temp
    state: directory

- name: Copy Notepad++ MSI into the Windows image
  ansible.windows.win_copy:
    src: files/custom/npp.8.9.1.Installer.x64.msi
    dest: C:\Temp\npp.8.9.1.Installer.x64.msi

- name: Install Notepad++ silently using MSI unattended mode
  ansible.windows.win_shell: |
    msiexec.exe /i C:\Temp\npp.8.9.1.Installer.x64.msi /qn /norestart
  args:
    creates: 'C:\Program Files\Notepad++\notepad++.exe'
  register: npp_install

- name: Verify Notepad++ installation succeeded
  ansible.windows.win_stat:
    path: 'C:\Program Files\Notepad++\notepad++.exe'
  register: npp_check

- name: Fail build if Notepad++ is not installed correctly
  ansible.builtin.fail:
    msg: "Notepad++ installation failed — notepad++.exe not found at expected path."
  when: not npp_check.stat.exists

- name: Remove Notepad++ MSI installer after installation
  ansible.windows.win_file:
    path: C:\Temp\npp.8.9.1.Installer.x64.msi
    state: absent
```

### 4.3 Verify on a Running Node

After building the image and deploying a cluster node from it, confirm Notepad++ is present:

```powershell
# Run from the Windows node over SSH or kubectl exec
Test-Path "C:\Program Files\Notepad++\notepad++.exe"
# Expected: True
```

---

## 5. Customization: Fluent Package v6.0 (Fluentd)

Fluent Package v6.0 is the successor to td-agent and provides Fluentd log collection on Windows. Installing it into the node image gives every Windows node a consistent, pre-configured logging agent that collects Kubernetes container log files and can forward them to any downstream destination (Elasticsearch, Splunk, a remote Fluentd aggregator).

**Fluent Package v6.0 install paths (Windows MSI defaults):**

| Path | Purpose |
|------|---------|
| `C:\opt\fluent` | Base install directory |
| `C:\opt\fluent\etc\fluent\fluentd.conf` | Configuration file |
| `C:\opt\fluent\bin\fluentd.bat` | CLI wrapper (used for config validation) |
| `C:\opt\fluent\log\` | Fluentd operational log output |
| `C:\opt\fluent\pos\` | Read offset tracking (never delete on running nodes) |
| `C:\opt\fluent\buffer\` | Temporary buffer for log records awaiting flush |
| Windows service | `fluentdwinsvc` |

### 5.1 Download the Fluent Package MSI

```bash
mkdir -p $HOME/vks-image-builder/ansible-windows/files/custom

curl -L -o $HOME/vks-image-builder/ansible-windows/files/custom/fluent-package-6.0.1-x64.msi \
    https://fluentd.cdn.cncf.io/lts/6/windows/fluent-package-6.0.1-x64.msi

ls -lh $HOME/vks-image-builder/ansible-windows/files/custom/fluent-package-6.0.1-x64.msi
```

### 5.2 Create the Fluentd Configuration File

The Fluentd configuration file defines what logs are collected, how records are enriched, and where they are sent. This file is deployed into the image during the build and picked up by the `fluentdwinsvc` service when the node boots.

Create `$HOME/vks-image-builder/ansible-windows/files/custom/fluentd.conf`:

```
# =============================================================================
# SECTION 0: GLOBAL SETTINGS
# =============================================================================
# log_level controls Fluentd's own operational verbosity.
# Use 'info' for production; 'debug' when troubleshooting.

<system>
  log_level info
</system>


# =============================================================================
# SECTION 1: INPUTS
# =============================================================================

# INPUT 1A: Tail Kubernetes container logs on this Windows node.
# The containerd runtime writes logs to C:\var\log\containers\<pod>_<ns>_<container>-<id>.log
# New log files matching the wildcard are picked up automatically as pods are scheduled.
# pos_file tracks read offsets — never delete it on a running system, or Fluentd
# will re-read all existing log files from the beginning and produce duplicates.
<source>
  @type tail
  @id in_tail_k8s_containers

  path C:\var\log\containers\*.log
  pos_file C:\opt\fluent\pos\containers.pos
  refresh_interval 5
  read_from_head true
  tag kube.windows

  <parse>
    @type none
  </parse>
</source>


# INPUT 1B: Forward receiver — accept logs pushed from other Fluent Bit / Fluentd agents.
# Listens on TCP/24224 (the standard Fluentd forward protocol port).
# Comment out this block entirely if you do not need log forwarding.
<source>
  @type forward
  @id in_forward
  bind 0.0.0.0
  port 24224
</source>


# =============================================================================
# SECTION 2: FILTERS
# =============================================================================

# FILTER 2A: Enrich kube.windows records with cluster name and node hostname.
# k8s_cluster reads the K8S_CLUSTER_NAME environment variable set on the node.
# k8s_node resolves to the Windows hostname at runtime.
# To set the cluster name before starting fluentdwinsvc:
#   [System.Environment]::SetEnvironmentVariable('K8S_CLUSTER_NAME','my-cluster','Machine')
<filter kube.windows>
  @type record_transformer
  @id add_cluster_and_node

  <record>
    k8s_cluster ${K8S_CLUSTER_NAME}
    k8s_node    ${hostname}
  </record>
</filter>


# =============================================================================
# SECTION 3: OUTPUTS
# =============================================================================
# Match directives are evaluated top to bottom. A record is consumed by the
# FIRST <match> whose tag pattern matches. Use @type copy to send to multiple
# destinations simultaneously.

# OUTPUT 3A: Print all logs to stdout — safe default for build validation
# and initial deployment. '**' matches every record regardless of tag.
<match **>
  @type stdout
  @id out_stdout
</match>


# OUTPUT 3B: Write kube.windows logs to a local file (currently inactive).
# This block is unreachable because 'match **' above consumes all records first.
# To activate file output alongside stdout, replace both <match> blocks with:
#
#   <match **>
#     @type copy
#     <store>
#       @type stdout
#     </store>
#     <store>
#       @type file
#       path C:\opt\fluent\log\kube-windows.log
#       append true
#       <buffer>
#         @type memory
#         flush_interval 5s
#       </buffer>
#     </store>
#   </match>
<match kube.windows>
  @type file
  @id out_file_local

  path C:\opt\fluent\log\kube-windows.log
  append true

  <buffer>
    @type memory
    flush_interval 5s
  </buffer>
</match>
```

**Key configuration decisions:**

- **`@type none` parser:** Windows container runtimes do not produce a uniform log format across all workloads. Treating log lines as raw strings ensures maximum compatibility. Add a JSON parser if your workloads produce consistent structured output.
- **`read_from_head true`:** On first boot, Fluentd reads any existing log content from the beginning so no logs are missed. Set to `false` if you only want logs produced after the agent starts.
- **`${K8S_CLUSTER_NAME}`:** Injected from an environment variable so the same image can be used across multiple clusters. If the variable is not set, the field is empty.
- **`match **` catch-all:** Ensures no records are silently dropped if no other match applies. This is the recommended safe default for build-time validation.

### 5.3 Create the Ansible Task File

Create `$HOME/vks-image-builder/ansible-windows/tasks/fluentd.yml`:

```yaml
# Create required working directories before the MSI installer runs.
- name: Ensure C:\Temp exists (installer staging directory)
  ansible.windows.win_file:
    path: C:\Temp
    state: directory

- name: Ensure Fluent v6 working directories exist
  ansible.windows.win_file:
    path: "{{ item }}"
    state: directory
  loop:
    - C:\opt\fluent
    - C:\opt\fluent\buffer
    - C:\opt\fluent\pos
    - C:\opt\fluent\log
    - C:\opt\fluent\etc\fluent

# Transfer the MSI from the build host into the Windows VM.
- name: Copy Fluent Package v6 MSI installer into the image
  ansible.windows.win_copy:
    src: files/custom/fluent-package-6.0.1-x64.msi
    dest: C:\Temp\fluent-package-6.0.1-x64.msi

# Silent, unattended install. The 'creates' guard makes this idempotent —
# msiexec is skipped on re-runs if fluentd.bat already exists.
- name: Install Fluent Package v6 silently (unattended)
  ansible.windows.win_shell: |
    msiexec.exe /i C:\Temp\fluent-package-6.0.1-x64.msi /qn /norestart
  args:
    creates: 'C:\opt\fluent\bin\fluentd.bat'
  register: fluent_pkg_install

# Verify fluentd.bat — the primary entry point for all Fluentd operations on Windows.
- name: Verify Fluent v6 CLI wrapper exists
  ansible.windows.win_stat:
    path: 'C:\opt\fluent\bin\fluentd.bat'
  register: fluentd_wrapper

- name: Fail build if Fluent v6 did not install correctly
  ansible.builtin.fail:
    msg: |
      Fluent Package v6 installation failed — fluentd.bat not found.
      msiexec return code: {{ fluent_pkg_install.rc }}
      stdout: {{ fluent_pkg_install.stdout | default('(empty)') }}
      stderr: {{ fluent_pkg_install.stderr | default('(empty)') }}
  when: not fluentd_wrapper.stat.exists

# Deploy the custom Fluentd configuration into the image.
- name: Backup existing fluentd.conf (if present)
  ansible.windows.win_copy:
    src: C:\opt\fluent\etc\fluent\fluentd.conf
    dest: C:\opt\fluent\etc\fluent\fluentd.conf.bak
    remote_src: yes
  ignore_errors: true

- name: Copy Fluent v6 default fluentd.conf into the image
  ansible.windows.win_copy:
    src: files/custom/fluentd.conf
    dest: C:\opt\fluent\etc\fluent\fluentd.conf

# Validate the config at build time — fails immediately on syntax errors
# or references to plugins that are not installed.
- name: Validate Fluentd configuration (v6 dry-run)
  ansible.windows.win_shell: |
    cmd.exe /c ""C:\opt\fluent\bin\fluentd.bat" -c "C:\opt\fluent\etc\fluent\fluentd.conf" --dry-run"
  register: fluentd_validate
  failed_when: fluentd_validate.rc != 0

# Verify the Windows service was registered by the MSI.
- name: Ensure Fluentd Windows service exists (fluentdwinsvc)
  ansible.windows.win_service:
    name: fluentdwinsvc
  register: fluent_service

- name: Fail if Fluentd v6 service is missing
  ansible.builtin.fail:
    msg: "Fluentd Windows service (fluentdwinsvc) not found — MSI registration may have failed."
  when: fluent_service.exists is not defined or not fluent_service.exists

# Configure the service for automatic startup and wait until running.
- name: Set Fluentd service to start automatically
  ansible.windows.win_service:
    name: fluentdwinsvc
    start_mode: auto

- name: Restart Fluentd v6 service to apply config
  ansible.windows.win_service:
    name: fluentdwinsvc
    state: restarted

- name: Wait until Fluentd v6 service is running
  ansible.windows.win_service:
    name: fluentdwinsvc
  register: fluent_service_state
  retries: 6
  delay: 5
  until: fluent_service_state.state == "running"

- name: Fail build if Fluentd service is not running
  ansible.builtin.fail:
    msg: "Fluentd v6 service did not reach running state within 30 seconds."
  when: fluent_service_state.state != "running"

# Remove the MSI installer to keep the golden image clean.
- name: Remove Fluent Package MSI installer (cleanup)
  ansible.windows.win_file:
    path: C:\Temp\fluent-package-6.0.1-x64.msi
    state: absent
```

> **Build-time config validation:** The `--dry-run` step parses and validates `fluentd.conf` without starting the service or opening any connections. If the config contains a syntax error or references a plugin that is not installed, the Packer build fails immediately with a clear error message. This prevents a broken configuration from making it into the published OVA.

### 5.4 Verify on a Running Node

```powershell
# Confirm the CLI wrapper is present
Test-Path "C:\opt\fluent\bin\fluentd.bat"
# Expected: True

# Check the service status
Get-Service fluentdwinsvc | Select-Object Name, Status, StartType

# View recent Fluentd service log entries
Get-EventLog -LogName Application -Source fluentdwinsvc -Newest 20
```

---

## 6. Customization: OpenSSH Server

Installing OpenSSH Server into the node image gives operators direct shell access to Windows nodes over SSH — essential for debugging container runtime issues, inspecting node-level networking, or running diagnostic commands when `kubectl exec` is unavailable.

This customization does not require a pre-downloaded installer file. OpenSSH Server is installed as a Windows optional capability directly from the Windows Update infrastructure (or a local WSUS/DISM source).

> **Security note:** Password authentication is enabled in this configuration for operational convenience. For production environments, consider switching to key-based authentication only and distributing `authorized_keys` through a separate provisioning step or GitOps process.

### 6.1 Create the Ansible Task File

Create `$HOME/vks-image-builder/ansible-windows/tasks/ssh-server.yml`:

```yaml
# Install OpenSSH Server from the Windows optional capabilities store.
# The 'creates' guard is idempotent — skips installation if sshd.exe already exists.
- name: Install OpenSSH Server capability (if not already installed)
  ansible.windows.win_shell: |
    powershell -NoProfile -Command "Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0"
  args:
    creates: C:\Windows\System32\OpenSSH\sshd.exe

# Validate the default sshd_config was created before attempting to modify it.
- name: Ensure sshd_config exists
  ansible.windows.win_stat:
    path: C:\ProgramData\ssh\sshd_config
  register: sshd_cfg

- name: Fail build if sshd_config is missing
  ansible.builtin.fail:
    msg: "C:\\ProgramData\\ssh\\sshd_config not found — OpenSSH Server installation may have failed."
  when: not sshd_cfg.stat.exists

# Each directive is patched using a PowerShell inline script that checks for
# an existing line, replaces it if found, or appends it if not. This is safe
# to run multiple times — the result is always the correct directive value.
- name: Force PasswordAuthentication yes in sshd_config
  ansible.windows.win_shell: |
    powershell -NoProfile -Command "
      $p='C:\ProgramData\ssh\sshd_config';
      $c=Get-Content $p;
      if ($c -match '^\s*PasswordAuthentication\s+') {
        $c = $c -replace '^\s*PasswordAuthentication\s+.*','PasswordAuthentication yes'
      } else {
        $c += 'PasswordAuthentication yes'
      }
      Set-Content -Path $p -Value $c -Encoding ascii
    "

- name: Ensure PubkeyAuthentication yes in sshd_config
  ansible.windows.win_shell: |
    powershell -NoProfile -Command "
      $p='C:\ProgramData\ssh\sshd_config';
      $c=Get-Content $p;
      if ($c -match '^\s*PubkeyAuthentication\s+') {
        $c = $c -replace '^\s*PubkeyAuthentication\s+.*','PubkeyAuthentication yes'
      } else {
        $c += 'PubkeyAuthentication yes'
      }
      Set-Content -Path $p -Value $c -Encoding ascii
    "

- name: Ensure PermitEmptyPasswords no in sshd_config
  ansible.windows.win_shell: |
    powershell -NoProfile -Command "
      $p='C:\ProgramData\ssh\sshd_config';
      $c=Get-Content $p;
      if ($c -match '^\s*PermitEmptyPasswords\s+') {
        $c = $c -replace '^\s*PermitEmptyPasswords\s+.*','PermitEmptyPasswords no'
      } else {
        $c += 'PermitEmptyPasswords no'
      }
      Set-Content -Path $p -Value $c -Encoding ascii
    "

# AllowUsers is an explicit allowlist — any account not listed is denied.
# Existing AllowUsers lines are removed first to prevent duplicates,
# which would cause sshd to fail to parse the config.
- name: Ensure Administrator account is allowed for SSH login
  ansible.windows.win_shell: |
    powershell -NoProfile -Command "
      $p='C:\ProgramData\ssh\sshd_config';
      $c=Get-Content $p;
      $c = $c | Where-Object { $_ -notmatch '^\s*AllowUsers\s+' }
      $c += 'AllowUsers Administrator'
      Set-Content -Path $p -Value $c -Encoding ascii
    "

# Add inbound firewall rule only if one does not already exist.
- name: Allow SSH inbound on TCP/22 (Windows Firewall)
  ansible.windows.win_shell: |
    powershell -NoProfile -Command "
      if (-not (Get-NetFirewallRule -DisplayName 'OpenSSH SSH Server (sshd)' -ErrorAction SilentlyContinue)) {
        New-NetFirewallRule -Name 'OpenSSH-Server-In-TCP' `
          -DisplayName 'OpenSSH SSH Server (sshd)' `
          -Direction Inbound -Protocol TCP -LocalPort 22 -Action Allow
      }
    "

# Set auto-start, restart to apply config changes, and verify service health.
- name: Set sshd service to start automatically
  ansible.windows.win_service:
    name: sshd
    start_mode: auto

- name: Restart sshd service to apply config changes
  ansible.windows.win_service:
    name: sshd
    state: restarted

- name: Wait until sshd service is running
  ansible.windows.win_service:
    name: sshd
  register: sshd_state
  retries: 6
  delay: 5
  until: sshd_state.state == "running"

- name: Fail build if sshd is not running
  ansible.builtin.fail:
    msg: "sshd service did not reach running state within 30 seconds after configuration."
  when: sshd_state.state != "running"
```

**sshd_config settings applied:**

| Directive | Value | Reason |
|-----------|-------|--------|
| `PasswordAuthentication` | `yes` | Enables password-based SSH logins |
| `PubkeyAuthentication` | `yes` | Allows SSH key authentication as an alternative |
| `PermitEmptyPasswords` | `no` | Baseline security hardening |
| `AllowUsers` | `Administrator` | Restricts SSH to the Administrator account |

### 6.2 Verify on a Running Node

```powershell
# Check SSH service status
Get-Service sshd | Select-Object Name, Status, StartType

# Confirm the firewall rule is in place
Get-NetFirewallRule -DisplayName 'OpenSSH SSH Server (sshd)' | Select-Object DisplayName, Enabled, Direction

# View the applied sshd_config
Get-Content C:\ProgramData\ssh\sshd_config
```

From the build host or any machine with network access to the node:

```bash
ssh Administrator@<node-ip>
```

---

## 7. Registering Customizations in main.yml

After creating all three task files, add import statements to the `ansible-windows` role entry point so they run during the Packer build:

```bash
cat >> $HOME/vks-image-builder/ansible-windows/tasks/main.yml << 'EOF'

- import_tasks: notepadpp.yml
- import_tasks: fluentd.yml
- import_tasks: ssh-server.yml
EOF
```

The `main.yml` file is executed sequentially by Ansible. Each import runs after the previous one completes successfully. If any task fails, the build stops immediately and the error is reported.

**Verify the imports were added correctly:**

```bash
tail -10 $HOME/vks-image-builder/ansible-windows/tasks/main.yml
```

Expected output:

```yaml
- import_tasks: notepadpp.yml
- import_tasks: fluentd.yml
- import_tasks: ssh-server.yml
```

---

## 8. Build and Verify

### 8.1 Confirm All Required Assets Are in Place

Before starting the build, verify all installer files are present:

```bash
ls -lh $HOME/vks-image-builder/ansible-windows/files/custom/
```

Expected output:

```
fluent-package-6.0.1-x64.msi
fluentd.conf
npp.8.9.1.Installer.x64.msi
```

### 8.2 Run the Image Build

Rebuild the Windows node image using the standard vks-image-builder workflow. The customizations run automatically as part of the Ansible provisioning phase:

```bash
cd $HOME/vks-image-builder

# Clean any previous build artifacts
make clean

# Start the image builder container
make run-artifacts-container

# (In a second terminal) Build the Windows image
make build-node-image \
  OS_TARGET=windows-2022-efi \
  KUBERNETES_VERSION=v1.31.2 \
  TKR_SUFFIX=<tkr-suffix>
```

During the build, Ansible output for each customization task is streamed to the terminal. Look for `ok`, `changed`, or `failed` status next to each task name. A `failed` status stops the build immediately.

### 8.3 Verify Customizations on a Deployed Node

Once the image is published to the content library and a cluster node is deployed from it, confirm all customizations are functioning:

```powershell
# Notepad++
Test-Path "C:\Program Files\Notepad++\notepad++.exe"

# Fluentd
Test-Path "C:\opt\fluent\bin\fluentd.bat"
Get-Service fluentdwinsvc | Select-Object Name, Status, StartType

# OpenSSH Server
Get-Service sshd | Select-Object Name, Status, StartType
Get-NetFirewallRule -DisplayName 'OpenSSH SSH Server (sshd)' | Select-Object DisplayName, Enabled
```

All commands above should return `True` or show `Status: Running` and `StartType: Automatic`.

### 8.4 Troubleshooting

| Symptom | Likely Cause | Resolution |
|---------|-------------|------------|
| `msiexec` task fails with non-zero RC | Installer file corrupt or wrong architecture | Re-download the MSI and verify checksum |
| `win_stat` shows file missing after install | MSI returned success but did not write files | Check `stdout`/`stderr` from the registered variable |
| Fluentd dry-run fails | Config syntax error or missing plugin | Check the error line in Ansible output and fix `fluentd.conf` |
| `fluentdwinsvc` service not found | MSI did not register the service | Check MSI installation logs in `C:\Windows\Temp\` |
| `sshd` service not running | sshd_config parse error | Run `sshd -t` on the node to validate the config |
| Build hangs indefinitely | Installer displaying a UI dialog | Ensure `/qn` flag is used in all `msiexec` calls |

---

*For the complete image build workflow including vSphere prerequisites, ISO upload, and OVA publication to the content library, see [Readme-create-windows2022-image.md](Readme-create-windows2022-image.md).*
