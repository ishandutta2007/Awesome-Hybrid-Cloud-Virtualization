# Awesome-Hybrid-Cloud-Virtualization

# Top Hybrid Cloud Virtualization Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Enterprise Hypervisors (KVM/QEMU/Xen), Kubernetes-Native Virtualization (KubeVirt), Hyperconverged Infrastructure (HCI), Virtual Desktop Infrastructure (VDI) & Hybrid VM Migration*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms / cloud virtualization services** and **open-source projects** for **Hybrid Cloud Virtualization**. These platforms and hypervisors run, cluster, live-migrate, and orchestrate virtual machines (VMs) seamlessly across on-premises data centers, bare-metal cloud nodes, and Kubernetes clusters—providing software-defined storage and networking, high-availability failover, snapshot backups, and browser/desktop VDI access.

**Examples** include Oracle Cloud VMware Solution (OCVS), VMware Cloud on AWS, Azure VMware Solution, Google Cloud VMware Engine, Nutanix Cloud Clusters (NC2), Red Hat OpenShift Virtualization, Citrix DaaS, Proxmox (Enterprise), Scale Computing, and HPE GreenLake (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for enterprise server virtualization & HCI platforms (`Proxmox VE`, `XCP-ng & Xen Orchestra`, `Harvester HCI`, `oVirt`, `OpenNebula`, `Apache CloudStack`, `OpenStack`), Kubernetes-native VM engines (`KubeVirt`, `Cozystack`, `Kube-OVN`), core hypervisors & microVMs (`KVM/QEMU`, `libvirt`, `Firecracker`, `Cloud Hypervisor`), and open-source VDI/backup suites (`Kasm Workspaces`, `Apache Guacamole`, `Proxmox Backup Server`) — ideal for virtualization architects, infrastructure engineers, SREs, and VMware migration teams.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Oracle Cloud VMware Solution (OCVS)](https://oracle.com)**  
  Customer-managed, bare-metal VMware Cloud Foundation environment on Oracle Cloud Infrastructure (OCI) giving enterprises full root vSphere/NSX/vSAN control across global cloud regions.

- **[VMware Cloud on AWS](https://amazon.com)**  
  Jointly engineered hybrid cloud service running VMware vSphere, vSAN, and NSX natively on dedicated bare-metal AWS EC2 infrastructure with low-latency AWS service access.

- **[Azure VMware Solution (AVS)](https://microsoft.com)**  
  Microsoft-managed private cloud service hosting VMware vSphere clusters on dedicated Azure bare-metal nodes with native Entra ID, Azure Arc, and ExpressRoute integration.

- **[Google Cloud VMware Engine (GCVE)](https://google.com)**  
  Fully managed Google Cloud service running native VMware SDDC stacks on isolated bare-metal hardware with 99.99% availability SLAs and BigQuery/VPC connectivity.

- **[Nutanix Cloud Clusters (NC2)](https://nutanix.com)**  
  Hybrid multicloud platform extending Nutanix AHV hypervisor and hyperconverged storage onto bare-metal AWS and Azure instances for seamless workload portability.

- **[Red Hat OpenShift Virtualization](https://redhat.com)**  
  Enterprise Kubernetes-native virtualization platform built on KubeVirt enabling organizations to run and manage VMs alongside containers on a unified OpenShift control plane.

- **[Citrix DaaS (Desktop as a Service)](https://citrix.com)**  
  Cloud-hosted Virtual Desktop Infrastructure (VDI) and application delivery platform orchestrating Windows and Linux virtual desktops across hybrid on-premises and cloud hypervisors.

- **[Proxmox VE Enterprise Subscription](https://proxmox.com)**  
  Enterprise support and vetted stable repositories for Proxmox Virtual Environment uniting KVM virtualization, LXC containers, Ceph storage, and SDN across hybrid clusters.

- **[Scale Computing Platform (SC//Platform)](https://scalecomputing.com)**  
  Edge-to-cloud hyperconverged virtualization platform combining KVM-based HyperCore virtualization, automated self-healing storage, and centralized fleet orchestration.

- **[HPE GreenLake for Private Cloud Enterprise](https://hpe.com)**  
  Managed hybrid cloud infrastructure delivering pay-per-use virtual machines, bare metal, and containers on premises with unified cloud management.

## Open-Source GitHub Projects

- **[Proxmox VE (`proxmox`)](https://github.com)**  
  AGPL-3.0 leading open-source enterprise server virtualization platform integrating KVM hypervisor, LXC containers, Ceph distributed storage, live migration, and HA clustering in a unified web UI.

- **[KubeVirt (`kubevirt/kubevirt`)](https://github.com)**  
  CNCF incubating Apache-2.0 virtualization add-on for Kubernetes allowing teams to run, schedule, and live-migrate traditional VMs natively alongside containers using `kubectl` and GitOps.

- **[Harvester (`harvester/harvester`)](https://github.com)**  
  Apache-2.0 modern open-source Hyperconverged Infrastructure (HCI) solution by SUSE built on Kubernetes, KubeVirt, and Longhorn as a turnkey bare-metal VMware replacement.

- **[XCP-ng & Xen Orchestra (`xcp-ng` & `vatesfr/xen-orchestra`)](https://github.com)**  
  GPL-3.0 / AGPL-3.0 turnkey enterprise Xen hypervisor platform paired with Xen Orchestra for web-based multi-pool VM management, continuous delta backups, and live migration.

- **[oVirt (`oVirt/ovirt-engine`)](https://github.com)**  
  Apache-2.0 distributed open-source enterprise virtualization management platform (upstream to Red Hat Virtualization) controlling large clusters of KVM hosts, storage domains, and virtual networks.

- **[OpenNebula (`OpenNebula/one`)](https://github.com)**  
  Apache-2.0 flexible open-source cloud and edge virtualization platform uniting KVM, Firecracker microVMs, LXC, and Kubernetes clusters with hybrid bursting to public clouds.

- **[Apache CloudStack (`apache/cloudstack`)](https://github.com)**  
  Apache-2.0 turnkey Infrastructure-as-a-Service (IaaS) cloud platform orchestrating KVM, VMware, and XCP-ng hypervisors with multi-tenant VPCs, SDN, and self-service portals.

- **[OpenStack (`openstack/openstack`)](https://github.com)**  
  Apache-2.0 industry-standard open-source cloud operating system orchestrating massive pools of KVM/QEMU virtual machines (Nova), block storage (Cinder), and virtual networks (Neutron).

- **[QEMU & KVM (`qemu/qemu`)](https://github.com)**  
  GPL-2.0 foundational open-source machine emulator and hardware-accelerated Linux Kernel Virtual Machine (KVM) hypervisor powering virtually all open-source cloud and enterprise virtualization platforms.

- **[libvirt (`libvirt/libvirt`)](https://github.com)**  
  LGPL-2.1 standardized virtualization API, daemon (`libvirtd`), and management toolkit unifying control over KVM/QEMU, Xen, LXC, and bhyve hypervisors.

- **[AWS Firecracker (`firecracker-microvm/firecracker`)](https://github.com)**  
  Apache-2.0 lightweight Virtual Machine Monitor (VMM) written in Rust utilizing Linux KVM to launch secure, multi-tenant microVMs in <125 milliseconds with minimal memory overhead.

- **[Cloud Hypervisor (`cloud-hypervisor/cloud-hypervisor`)](https://github.com)**  
  Apache-2.0 modern, Rust-based open-source VMM built on KVM/MSHV engineered specifically for running modern cloud-native Linux and Windows workloads with minimal attack surface.

- **[Cozystack (`cozystack/cozystack`)](https://github.com)**  
  Apache-2.0 open-source PaaS and virtualization platform built on Talos Linux, KubeVirt, Cilium, and LINSTOR providing self-service VMs, Kubernetes clusters, and DBaaS on bare metal.

- **[Apache Guacamole (`apache/guacamole-client`)](https://github.com)**  
  Apache-2.0 clientless remote desktop gateway (VDI) providing browser-based HTML5 access to virtualized Windows and Linux desktops over RDP, VNC, and SSH without plugins.

- **[Kasm Workspaces (`kasmtech/workspaces-images`)](https://github.com)**  
  Open-source containerized desktop and browser-isolation streaming platform delivering on-demand virtualized Linux/Windows workspaces directly inside web browsers.

- **[Proxmox Backup Server (`proxmox/proxmox-backup`)](https://github.com)**  
  AGPL-3.0 enterprise-grade open-source backup solution written in Rust engineered for incremental, deduplicated, Zstandard-compressed, and client-side encrypted VM and container backups.

- **[virt-v2v (`libguestfs/virt-v2v`)](https://github.com)**  
  GPL-2.0 open-source VM migration toolkit converting and importing virtual machines from VMware vSphere/ESXi, Hyper-V, and Xen directly onto KVM, Proxmox, oVirt, and OpenStack.

### Additional Strong Open-Source Options

- **[Incus (`lxc/incus`)](https://github.com)** for an Apache-2.0 modern, community-led system container and virtual machine manager offering a unified REST API and clustering over QEMU and LXC.
- **[Cockpit + Cockpit-Machines (`cockpit-project/cockpit-machines`)](https://github.com)** for an LGPL-2.1 lightweight, web-based Linux server administration interface managing local KVM/libvirt virtual machines and storage pools.
- **[FreeBSD bhyve & vm-bhyve (`churchers/vm-bhyve`)](https://github.com)** for a BSD-2-Clause lightweight type-2 hypervisor and ZFS-integrated VM manager on FreeBSD hosts.
