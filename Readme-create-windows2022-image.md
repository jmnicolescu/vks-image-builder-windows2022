<!--
title: "Building Kubernetes Node Images for vSphere Kubernetes Service with vks-image-builder"
description: "Step-by-step guide to building Photon, Ubuntu, and Windows Server 2022 node images for VKS clusters running on VMware Cloud Foundation 9 using vks-image-builder, Packer, and Ansible."
author: Julius Nicolescu
date: 2026-03-12
keywords: Kubernetes, VKS, vSphere Kubernetes Service, VMware Cloud Foundation, VCF 9, Kubernetes node image, vks-image-builder, kubernetes-image-builder, Tanzu Kubernetes Cluster
-->

# Building Kubernetes Node Images for vSphere Kubernetes Service with vks-image-builder

*A step-by-step guide to building Photon, Ubuntu, and Windows Server 2022 node images for VKS clusters running on VMware Cloud Foundation 9.*

**Author:** Julius Nicolescu
**Date:** March 2026

---

## Overview

vSphere Kubernetes Service (VKS) requires pre-built node images — OVA files containing a specific Kubernetes version alongside the container runtime, CNI plugins, and all OS-level prerequisites. VMware provides the **vks-image-builder** tool to automate this process. It uses HashiCorp Packer inside a Docker container to provision a VM in vSphere, configure it with Ansible, and export the result as an OVA.

This guide covers building all three supported Linux images and the Windows Server 2022 image, then publishing them to a vSphere Content Library and registering them with a VKS Supervisor.

**Supported OS targets:**

| OS Target | Description |
|-----------|-------------|
| `photon-5` | VMware Photon OS 5 |
| `ubuntu-2204-efi` | Ubuntu 22.04 LTS (EFI) |
| `ubuntu-2404-efi` | Ubuntu 24.04 LTS (EFI) |
| `windows-2022-efi` | Windows Server 2022 (EFI) |

---

## Table of Contents

1. [References](#1-references)
2. [Prerequisites](#2-prerequisites)
3. [Build Host Preparation](#3-build-host-preparation)
4. [Clone the vks-image-builder Repository](#4-clone-the-vks-image-builder-repository)
5. [Configure the vSphere Connection](#5-configure-the-vsphere-connection)
6. [Build the Ubuntu 24.04 Node Image](#6-build-the-ubuntu-2404-node-image)
7. [Build the Photon 5 Node Image](#7-build-the-photon-5-node-image)
8. [Build the Windows Server 2022 Node Image](#8-build-the-windows-server-2022-node-image)
9. [Publish Images to a vSphere Content Library](#9-publish-images-to-a-vsphere-content-library)
10. [Register the Content Library with the Supervisor](#10-register-the-content-library-with-the-supervisor)
11. [Verify the Images are Available](#11-verify-the-images-are-available)

---

## 1. References

| Resource | Link |
|----------|------|
| vks-image-builder GitHub | https://github.com/vmware/vks-image-builder |
| vks-image-builder tutorial | https://github.com/vmware/vks-image-builder/blob/main/docs/examples/tutorial_building_an_image.md |
| vks-image-builder Windows docs | https://github.com/vmware/vks-image-builder/blob/main/docs/windows.md |
| Kubernetes Image Builder (upstream) | https://github.com/kubernetes-sigs/image-builder |
| Kubernetes Image Builder — vSphere | https://image-builder.sigs.k8s.io/capi/providers/vsphere |
| VKS Kubernetes Releases docs | https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vsphere-supervisor-services-and-standalone-components/latest/managing-vsphere-kubernetes-service/administering-kubernetes-releases-for-tkg-service-clusters/using-kubernetes-releases-with-tkg-service-clusters.html |
| Windows Server 2022 download | https://www.microsoft.com/en-us/evalcenter/download-windows-server-2022 |
| VMware Tools download | https://knowledge.broadcom.com/external/article/368758/downloading-vmware-tools.html |
| Sample autounattend.xml | https://raw.githubusercontent.com/kubernetes-sigs/image-builder/refs/heads/main/images/capi/packer/ova/windows/windows-2022-efi/autounattend.xml |

---

## 2. Prerequisites

### Software on the build host

| Tool | Purpose |
|------|---------|
| Docker (linux/amd64) | Runs the image builder and artifact server containers |
| `govc` | vSphere CLI — uploads ISOs and manages content libraries |
| `git` | Clones the vks-image-builder repository |
| `curl` | Downloads the Windows unattended answer file |
| `make` | Drives the build pipeline |

### Required ISO files — obtain separately

| File | Purpose |
|------|---------|
| `en-us_windows_server_2022_v21H2_x64_dvd_20348.iso` | Windows Server 2022 installation media |
| `VMware-Tools-windows-12.5.4-24964629.iso` | VMware Tools for Windows |

### vSphere environment

- vCenter Server with a cluster, datastore, and VM network reachable from the build host
- A VM folder for image builder VMs (e.g., `vcf9-content`)
- A **DRS override rule** pinning the Packer VM to a single ESXi host — vMotion during the build causes the build to hang

### Network

- TCP ports **8080–8090** open on the build host firewall (Packer HTTP server)
- The build host IP must be reachable from the vSphere VM network

---

## 3. Build Host Preparation

### 3.1 Open firewall ports

Packer runs an HTTP server on the build host to serve files to the provisioned VM. Open the required port range:

```bash
firewall-cmd --permanent --add-port=8080-8090/tcp
firewall-cmd --reload
firewall-cmd --list-all
```

### 3.2 Clean up previous build state

Remove stale workspace directories and Docker artefacts before starting a new build:

```bash
# Remove previous workspace directories
rm -rf $HOME/image-builder $HOME/vks-image-builder

# Stop and remove all Docker containers
docker stop $(docker ps -q)
docker rm $(docker ps -aq)

# Remove all Docker images
docker rmi -f $(docker images -aq)

# Verify clean state
docker ps -a
docker images
```

---

## 4. Clone the vks-image-builder Repository

```bash
git clone https://github.com/vmware/vks-image-builder.git $HOME/vks-image-builder

cd $HOME/vks-image-builder

# Confirm all supported OS targets are listed
make list-supported-os
```

Expected output:

```
        photon-5
 ubuntu-2204-efi
 ubuntu-2404-efi
windows-2022-efi
```

---

## 5. Configure the vSphere Connection

The common vSphere connection settings are stored in `packer-variables/vsphere.j2`. This file is shared across all OS targets.

```bash
cat << 'EOF' > $HOME/vks-image-builder/packer-variables/vsphere.j2
{
    "vcenter_server":    "vcsa01.vcf.nicolescu.org",
    "username":          "administrator@vsphere.local",
    "password":          "<your-vcenter-password>",
    "datacenter":        "lab-dc01",
    "datastore":         "lab-cl01-ds-vsan01",
    "folder":            "vcf9-content",
    "cluster":           "lab-cl01",
    "network":           "lab-cl01-vds01-pg-vm-mgmt",
    "insecure_connection": "true",
    "linked_clone":      "true",
    "create_snapshot":   "true",
    "destroy":           "true"
}
EOF
```

**Key parameter notes:**

| Parameter | Description |
|-----------|-------------|
| `folder` | vSphere VM folder where the Packer build VM is created |
| `destroy` | When `true`, the build VM is deleted from vSphere after the OVA is exported — the OVA file on disk is kept |
| `create_snapshot` | Required by the Packer vSphere provider for the OVA export process |
| `insecure_connection` | Skips TLS verification — set to `false` if using a trusted vCenter certificate |

### Create the vSphere VM folder

```bash
export GOVC_URL='https://vcsa01.vcf.nicolescu.org'
export GOVC_USERNAME='administrator@vsphere.local'
export GOVC_PASSWORD='<your-vcenter-password>'
export GOVC_INSECURE=1

govc folder.create /lab-dc01/vm/vcf9-content
```

---

## 6. Build the Ubuntu 24.04 Node Image

### 6.1 Determine the TKR suffix

The `TKR_SUFFIX` must match a Kubernetes release available on your Supervisor:

```bash
kubectl get kubernetesrelease | grep v1.34.1
# v1.34.1---vmware.1-vkr.5   v1.34.1+vmware.1-vkr.5   True   True
#                      ^^^^^
```

### 6.2 Configure the Ubuntu ISO source

```bash
cat << 'EOF' > $HOME/vks-image-builder/packer-variables/ubuntu-2404-efi/vsphere-ubuntu.j2
{
    "iso_checksum":      "c3514bf0056180d09376462a7a1b4f213c1d6e8ea67fae5c25099c6fd3d8274b",
    "iso_checksum_type": "sha256",
    "iso_url":           "https://releases.ubuntu.com/noble/ubuntu-24.04.3-live-server-amd64.iso"
}
EOF
```

### 6.3 Set environment variables and run the build

```bash
export IMAGE_ARTIFACTS_PATH=$HOME/image-builder/image
export ARTIFACTS_CONTAINER_PORT=8081
export PACKER_HTTP_PORT=8082
export KUBERNETES_VERSION=v1.34.1+vmware.1
export TKR_SUFFIX=vkr.5
export DEBUGGING=true

cd $HOME/vks-image-builder

make clean
make run-artifacts-container
make build-image-builder-container

make build-node-image OS_TARGET=ubuntu-2404-efi TKR_SUFFIX=vkr.5 HOST_IP=192.168.200.7
```

### 6.4 Follow the build logs

```bash
docker logs -f v1.34.1---vmware.1-ubuntu-2404-efi-image-builder
```

---

## 7. Build the Photon 5 Node Image

### 7.1 Set environment variables and run the build

```bash
export IMAGE_ARTIFACTS_PATH=$HOME/image-builder/image
export ARTIFACTS_CONTAINER_PORT=8081
export PACKER_HTTP_PORT=8082
export KUBERNETES_VERSION=v1.34.1+vmware.1
export TKR_SUFFIX=vkr.5
export DEBUGGING=true

cd $HOME/vks-image-builder

make clean
make run-artifacts-container
make build-image-builder-container

make build-node-image OS_TARGET=photon-5 TKR_SUFFIX=vkr.5 HOST_IP=192.168.200.7
```

### 7.2 Follow the build logs

```bash
docker logs -f v1.34.1---vmware.1-photon-5-image-builder
```

---

## 8. Build the Windows Server 2022 Node Image

The Windows build requires additional preparation steps compared to Linux: the installation ISO and VMware Tools ISO must be uploaded to vSphere, and an unattended answer file must be prepared to drive the Windows setup non-interactively.

> **Important:** Create a DRS VM-Host affinity rule to pin the Packer VM to a single ESXi host before starting the build. If the VM is migrated by DRS during the build, Packer loses its WinRM connection and the build hangs indefinitely.

**Supported Windows Server 2022 editions:**

| Edition | Description |
|---------|-------------|
| `SERVERSTANDARD` | Standard with Desktop Experience (full GUI) — recommended for VKS |
| `SERVERSTANDARDCORE` | Standard Server Core (no GUI) |
| `SERVERDATACENTER` | Datacenter with Desktop Experience |
| `SERVERDATACENTERCORE` | Datacenter Server Core |

### 8.1 Upload Windows ISOs to vSphere

```bash
export GOVC_URL='https://vcsa01.vcf.nicolescu.org'
export GOVC_USERNAME='administrator@vsphere.local'
export GOVC_PASSWORD='<your-vcenter-password>'
export GOVC_INSECURE=1

# Upload Windows Server 2022 installation ISO
govc datastore.upload \
  --ds="lab-cl01-ds-vsan01" \
  --dc="lab-dc01" \
  /data/ISO/en-us_windows_server_2022_v21H2_x64_dvd_20348.iso \
  ISO/en-us_windows_server_2022_v21H2_x64_dvd_20348.iso

# Upload VMware Tools ISO
govc datastore.upload \
  --ds="lab-cl01-ds-vsan01" \
  --dc="lab-dc01" \
  /data/ISO/VMware-Tools-windows-12.5.4-24964629.iso \
  ISO/VMware-Tools-windows-12.5.4-24964629.iso
```

### 8.2 Configure Windows-specific Packer variables

Create the Windows ISO path variable file pointing to the uploaded ISOs:

```bash
cat << 'EOF' > $HOME/vks-image-builder/packer-variables/windows/vsphere-windows.j2
{
    "os_iso_path":      "[lab-cl01-ds-vsan01] ISO/en-us_windows_server_2022_v21H2_x64_dvd_20348.iso",
    "vmtools_iso_path": "[lab-cl01-ds-vsan01] ISO/VMware-Tools-windows-12.5.4-24964629.iso"
}
EOF
```

The path format uses the vSphere datastore bracket notation: `[datastore-name] path/to/file.iso`.

### 8.3 Prepare the Windows unattended answer file

The `autounattend.xml` answer file drives fully automated, non-interactive Windows installation. Download the upstream reference file and apply environment-specific patches:

```bash
mkdir -p $HOME/image-builder/image

# Download the upstream reference answer file
curl https://raw.githubusercontent.com/kubernetes-sigs/image-builder/refs/heads/main/images/capi/packer/ova/windows/windows-2022-efi/autounattend.xml \
  -o $HOME/image-builder/windows_autounattend-default.xml

# Keep the original as a backup
cp $HOME/image-builder/windows_autounattend-default.xml \
   $HOME/image-builder/windows_autounattend.xml

# Set the Administrator password used during unattended Windows setup
sed -i 's|<Value></Value>|<Value><your-admin-password></Value>|g' \
    $HOME/image-builder/windows_autounattend.xml

# Switch from Server Core to the full Desktop Experience edition
sed -i 's|<Value>Windows Server 2022 SERVERSTANDARDCORE</Value>|<Value>Windows Server 2022 SERVERSTANDARD</Value>|g' \
    $HOME/image-builder/windows_autounattend.xml
```

### 8.4 Set the Windows Administrator password in Packer variables

Packer uses the Administrator password to connect to the VM over WinRM after Windows installation completes. This password must match the one set in `autounattend.xml`:

```bash
sed -i '/"enable_auto_kubelet_service_restart": "false"/c\
  "enable_auto_kubelet_service_restart": "false",\
  "windows_admin_password": "<your-admin-password>"' \
  $HOME/vks-image-builder/packer-variables/windows/default-args-windows.j2
```

### 8.5 Set environment variables and run the build

```bash
export IMAGE_ARTIFACTS_PATH=$HOME/image-builder/image
export ARTIFACTS_CONTAINER_PORT=8081
export PACKER_HTTP_PORT=8082
export KUBERNETES_VERSION=v1.34.1+vmware.1
export TKR_SUFFIX=vkr.5
export DEBUGGING=true
export WINDOWS_ADMIN_PASSWORD='<your-admin-password>'

cd $HOME/vks-image-builder

make clean
make run-artifacts-container
make build-image-builder-container
make list-supported-os

make build-node-image \
  OS_TARGET=windows-2022-efi \
  TKR_SUFFIX=vkr.5 \
  HOST_IP=192.168.200.7 \
  ARTIFACTS_CONTAINER_PORT=8081 \
  PACKER_HTTP_PORT=8082 \
  IMAGE_ARTIFACTS_PATH=$HOME/image-builder/image \
  AUTO_UNATTEND_ANSWER_FILE_PATH=$HOME/image-builder/windows_autounattend.xml \
  WINDOWS_ADMIN_PASSWORD='<your-admin-password>'
```

**Build parameters:**

| Parameter | Description |
|-----------|-------------|
| `OS_TARGET` | The OS image to build — `windows-2022-efi` for Windows Server 2022 |
| `TKR_SUFFIX` | TKR suffix label — must match a value from `kubectl get kubernetesrelease` |
| `HOST_IP` | IP address of the build host as reachable from the vSphere VM network |
| `ARTIFACTS_CONTAINER_PORT` | Port the Kubernetes release artifact server listens on |
| `PACKER_HTTP_PORT` | Port Packer's HTTP server uses to serve the answer file to the VM |
| `IMAGE_ARTIFACTS_PATH` | Host directory where the completed OVA is written |
| `AUTO_UNATTEND_ANSWER_FILE_PATH` | Full path to the customized `autounattend.xml` |
| `WINDOWS_ADMIN_PASSWORD` | Administrator password — must match `autounattend.xml` |

### 8.6 Follow the build logs

```bash
docker logs -f v1.34.1---vmware.1-windows-2022-efi-image-builder
```

The build runs through these phases:

| Phase | Duration | Description |
|-------|----------|-------------|
| Boot & Windows Setup | ~20–30 min | VM boots from ISO; `autounattend.xml` drives unattended installation and reboots |
| WinRM Connect | ~2–5 min | Packer waits for WinRM to become available, then connects |
| Ansible Provisioning | ~30–45 min | Installs containerd, kubelet, CNI, and any custom packages |
| Sysprep & Export | ~10–15 min | Windows is sysprepped, VM is shut down, OVA is exported |

### 8.7 Troubleshooting

| Symptom | Cause | Resolution |
|---------|-------|------------|
| Build hangs after "Waiting for WinRM" | Packer VM was vMotioned mid-build | Add a DRS VM-Host affinity rule to pin the VM to its initial host |
| WinRM connection refused | Password mismatch or Windows Firewall blocking port 5986 | Verify the password matches in both `autounattend.xml` and `WINDOWS_ADMIN_PASSWORD` |
| HTTP 404 on answer file fetch | Packer HTTP server unreachable | Ensure `PACKER_HTTP_PORT` is open on the build host firewall and `HOST_IP` is correct |
| Artifact container fails to start | Kubernetes release unavailable | Verify `KUBERNETES_VERSION` is a valid release and the build host has registry access |

### 8.8 Open a shell inside the build container

If you need to inspect the build environment directly:

```bash
docker exec -it v1.34.1---vmware.1-windows-2022-efi-image-builder /bin/bash
```

---

## 9. Publish Images to a vSphere Content Library

After all builds complete, OVA files are written to `$IMAGE_ARTIFACTS_PATH`. Both the Linux control plane images and the Windows node image must be in the same Content Library — even a Windows-only workload cluster requires Linux VMs for the Kubernetes control plane.

```bash
export GOVC_URL='https://vcsa01.vcf.nicolescu.org'
export GOVC_USERNAME='administrator@vsphere.local'
export GOVC_PASSWORD='<your-vcenter-password>'
export GOVC_INSECURE=1

# Create the content library
govc library.create -ds lab-cl01-ds-vsan01 vcf9-content-library

# Enable self-signed certificate acceptance
govc library.update -k=true vcf9-content-library

# Upload all OVAs
vcf_library_item=(
    "$HOME/image-builder/image/ova-photon-5/photon-5-amd64-v1.34.1---vmware.1-vkr.5.ova"
    "$HOME/image-builder/image/ova-ubuntu-2404/ubuntu-2404-amd64-v1.34.1---vmware.1-vkr.5.ova"
    "$HOME/image-builder/image/ova-windows-2022/windows-2022-amd64-v1.34.1---vmware.1-vkr.5.ova"
)

for item in "${vcf_library_item[@]}"; do
    echo "Uploading [ ${item} ]"
    govc library.import vcf9-content-library "${item}"
done
```

---

## 10. Register the Content Library with the Supervisor

The content library is registered at the Supervisor level and applies to all vSphere Namespaces on that Supervisor — it is not scoped per namespace.

### Via the vSphere UI

1. Navigate to **Supervisor Management** → **Supervisors** → select your supervisor
2. Select **Configure** → **General**
3. Under **Kubernetes Service**, add `vcf9-content-library`

### Upgrade the VKS Service version (if required)

If your target Kubernetes version requires a newer VKS Service version:

1. Navigate to **Supervisor Management** → **Services** → **Kubernetes Service**
2. Select **Actions** → **Manage Service**
3. Update the version — for example, from `3.4.1-embedded+v1.33` to `3.5.0+v1.34`

### Verify via the VCF CLI

```bash
export SUPERVISOR_IP=192.168.230.7

# Refresh the supervisor context
vcf context refresh supervisor --insecure-skip-tls-verify

# Switch to the supervisor namespace
vcf context use supervisor

# List all available Kubernetes releases
vcf kubernetes-release get
```

The newly built release should appear with `COMPATIBLE: True` and `ACTIVE: True`:

```
NAME                         VERSION                    COMPATIBLE  ACTIVE
v1.34.1---vmware.1-vkr.5    v1.34.1+vmware.1-vkr.5    True        True
```

---

## 11. Verify the Images are Available

After the Content Library synchronizes, the Supervisor creates VirtualMachineImage (VMI) objects for each imported OVA. Verify all images are present:

```bash
# List all OS images for the target Kubernetes version
kubectl get osimage | grep v1.34.1+vmware.1
```

Expected output — all three OS types must appear:

```
NAME                   VERSION              OS       VERSION  ARCH   TYPE  AGE
vmi-12cf4a77696ba5e9b  v1.34.1+vmware.1    ubuntu   24.04    amd64  cvmi  6m27s
vmi-3e6b8fed8bc27e20d  v1.34.1+vmware.1    photon   5        amd64  cvmi  3d2h
vmi-6ddf7f28cfef477f8  v1.34.1+vmware.1    windows  2022     amd64  cvmi  5m6s
```

```bash
# Confirm the vkr.5-suffixed images are present as ClusterVirtualMachineImages
kubectl get cvmi | grep vkr.5
```

Expected output:

```
NAME                   DISPLAY-NAME                                       TYPE  K8S-VERSION
vmi-12cf4a77696ba5e9b  ubuntu-2404-amd64-v1.34.1---vmware.1-vkr.5        OVF   v1.34.1+vmware.1-vkr.4
vmi-6ddf7f28cfef477f8  windows-2022-amd64-v1.34.1---vmware.1-vkr.5       OVF   v1.34.1+vmware.1-vkr.4
vmi-706ea95af1adaba0b  photon-5-amd64-v1.34.1---vmware.1-vkr.5           OVF   v1.34.1+vmware.1-vkr.4
```

All three images are now available for use in VKS cluster node pools. Windows node pools can reference the `windows-2022` image; Linux control planes and Linux node pools use the Ubuntu or Photon images.

---

## References

| Resource | Link |
|----------|------|
| vks-image-builder GitHub | https://github.com/vmware/vks-image-builder |
| vks-image-builder Windows build docs | https://github.com/vmware/vks-image-builder/blob/main/docs/windows.md |
| vks-image-builder tutorial | https://github.com/vmware/vks-image-builder/blob/main/docs/examples/tutorial_building_an_image.md |
| Kubernetes Image Builder (upstream) | https://image-builder.sigs.k8s.io/capi/providers/vsphere |
| VKS Kubernetes Releases documentation | https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vsphere-supervisor-services-and-standalone-components/latest/managing-vsphere-kubernetes-service/administering-kubernetes-releases-for-tkg-service-clusters/using-kubernetes-releases-with-tkg-service-clusters.html |
| Provisioning TKG clusters with Windows node pools | https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vsphere-supervisor-services-and-standalone-components/latest/managing-vsphere-kuberenetes-service-clusters-and-workloads/provisioning-tkg-service-clusters/provisioning-tkg-cluster-with-windowns-node-pools.html |
| Windows Server 2022 evaluation download | https://www.microsoft.com/en-us/evalcenter/download-windows-server-2022 |
| VMware Tools download | https://knowledge.broadcom.com/external/article/368758/downloading-vmware-tools.html |
| Sample autounattend.xml | https://raw.githubusercontent.com/kubernetes-sigs/image-builder/refs/heads/main/images/capi/packer/ova/windows/windows-2022-efi/autounattend.xml |
