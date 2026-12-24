# Awesome-Enterprise-Kubernetes-Platform

# Top Enterprise Kubernetes Platform Ecosystem

**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  
*Focused on Multi-Cluster Kubernetes Management, Immutable Container Operating Systems, Cluster Lifecycle Automation (Cluster API), GitOps Delivery, eBPF Networking & Service Meshes*  
**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Enterprise Kubernetes Platforms**. These platforms, distributions, and cloud-native control planes simplify deploying, upgrading, securing, and governing multi-cluster Kubernetes fleets across on-premises data centers, bare-metal servers, hybrid clouds, and edge environments—uniting centralized RBAC, declarative Cluster API lifecycle management, GitOps continuous delivery, eBPF networking, and virtual clusters.

**Examples** include Oracle Red Hat OpenShift on OCI, Red Hat OpenShift Container Platform, SUSE Rancher Prime, VMware Tanzu (Broadcom), Platform9, Spectro Cloud Palette, Mirantis Kubernetes Engine, D2iQ Kommander (Nutanix Kubernetes Platform), Amazon EKS Anywhere, and Google Distributed Cloud (Anthos) (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, multi-cluster Kubernetes management planes (Rancher, OKD, KubeSphere, Karmada, Clastix Kamaji), immutable Kubernetes OS & lightweight distributions (Talos Linux, K3s, RKE2, MicroK8s, Flatcar Container Linux), Cluster API lifecycle & virtual clusters (Cluster API, vCluster), and GitOps/eBPF foundational engines (Argo CD, Flux CD, Cilium) — ideal for platform engineers, Kubernetes administrators, SREs, and cloud architects.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Oracle Red Hat OpenShift on OCI & Oracle Container Engine (OKE)](https://oracle.com)**  
  Enterprise hybrid cloud Kubernetes offering uniting certified Red Hat OpenShift deployments on Oracle Cloud Infrastructure (OCI) with managed OKE clusters and bare-metal performance.

- **[Red Hat OpenShift Container Platform](https://redhat.com)**  
  Industry-benchmark enterprise Kubernetes application platform bundling RHEL CoreOS, built-in CI/CD, OperatorHub, OVN-Kubernetes networking, virtualization (OpenShift Virtualization), and Advanced Cluster Management.

- **[SUSE Rancher Prime](https://suse.com)**  
  Enterprise-supported multi-cluster Kubernetes management platform providing centralized RBAC authentication, fleet GitOps, Longhorn storage, NeuVector security, and lifecycle control across any CNCF distribution.

- **[VMware Tanzu Platform (Broadcom)](https://vmware.com)**  
  Enterprise Kubernetes and application delivery platform integrating vSphere Kubernetes Service (VKS), Tanzu Mission Control multi-cluster governance, and Spring/Cloud Foundry developer workflows.

- **[Platform9 Managed Kubernetes (PMK)](https://platform9.com)**  
  SaaS-managed hybrid Kubernetes control plane delivering zero-touch upgrades, 24/7 SLA monitoring, and bare-metal/VM cluster orchestration without requiring self-hosted management infrastructure.

- **[Spectro Cloud Palette](https://spectrocloud.com)**  
  Full-stack enterprise Kubernetes management platform modeling entire clusters—from OS and K8s to CNI, CSI, and service mesh—as declarative Cluster Profiles across cloud, data center, and edge.

- **[Mirantis Kubernetes Engine (MKE)](https://mirantis.com)**  
  Enterprise container orchestration platform supporting both Kubernetes and Docker Swarm workloads with FIPS 140-3 validated cryptography, RBAC, and Mirantis Container Runtime.

- **[Nutanix Kubernetes Platform (formerly D2iQ Kommander)](https://nutanix.com)**  
  Enterprise multi-cluster Kubernetes management suite providing fleet-wide policy governance, centralized observability, cost management, and standardized Cluster API provisioning.

- **[Amazon EKS & EKS Anywhere](https://amazon.com)**  
  Managed cloud and hybrid Kubernetes platform extending the Amazon EKS distribution onto on-premises VMware vSphere and bare-metal hardware with consistent tooling and AWS console visibility.

- **[Google Distributed Cloud (formerly Google Anthos)](https://google.com)**  
  Hybrid and multi-cloud Kubernetes platform uniting GKE Enterprise fleet management, Anthos Config Management, Cloud Service Mesh, and on-premises bare-metal/VMware runtimes.

## Open-Source GitHub Projects

- **[Rancher (`rancher/rancher`)](https://github.com)**  
  Flagship open-source multi-cluster Kubernetes management platform offering an intuitive web UI, centralized SSO/RBAC across clusters, Fleet GitOps, app catalogs, and cluster provisioning.

- **[OKD (`okd-project/okd` - Community OpenShift)](https://github.com)**  
  The upstream open-source community distribution of Kubernetes that powers Red Hat OpenShift, featuring Fedora CoreOS, integrated web console, Operators, and developer pipelines.

- **[Talos Linux (`siderolabs/talos`)](https://github.com)**  
  Modern, immutable, minimal open-source Linux operating system engineered exclusively for Kubernetes—eliminating SSH and shells in favor of a declarative, mTLS-secured gRPC API.

- **[K3s (`k3s-io/k3s`)](https://github.com)**  
  CNCF sandbox lightweight, certified Kubernetes distribution packaged as a single <100MB binary ideal for edge locations, CI/CD, branch offices, and resource-constrained servers.

- **[RKE2 (`rancher/rke2` - Rancher Kubernetes Engine 2)](https://github.com)**  
  Security-hardened, CNCF-certified open-source Kubernetes distribution focusing on CIS Benchmark compliance, FIPS 140-2/140-3 readiness, and enterprise data center workloads.

- **[KubeSphere (`kubesphere/kubesphere`)](https://github.com)**  
  Distributed, multi-tenant open-source enterprise Kubernetes container platform featuring a rich web console, built-in DevOps pipelines, observability, app store, and multi-cluster federation.

- **[Cluster API (`kubernetes-sigs/cluster-api`)](https://github.com)**  
  Official Kubernetes SIG open-source project bringing declarative, Kubernetes-style APIs to automate cluster creation, configuration, scaling, and zero-downtime upgrades across AWS, Azure, GCP, vSphere, and bare metal.

- **[vCluster (`loft-sh/vcluster`)](https://github.com)**  
  Popular open-source virtual Kubernetes cluster engine running lightweight, fully isolated certified K8s control planes inside namespaces of a shared host cluster for multi-tenancy and cost reduction.

- **[Kamaji (`clastix/kamaji`)](https://github.com)**  
  Open-source hosted control-plane manager running dozens of tenant Kubernetes control planes as standard pods inside a single management cluster (open-source EKS/AKS/GKE architecture).

- **[Karmada (`karmada-io/karmada`)](https://github.com)**  
  CNCF open-source multi-cloud and multi-cluster Kubernetes orchestration system enabling teams to schedule workloads, fail over, and propagate policies across heterogeneous clusters seamlessly.

- **[MicroK8s (`canonical/microk8s`)](https://github.com)**  
  Zero-ops, snap-packaged open-source upstream Kubernetes distribution from Canonical featuring one-command add-ons for DNS, Istio, Cilium, GPU support, and high-availability clustering.

- **[Flatcar Container Linux (`flatcar/Flatcar`)](https://github.com)**  
  CNCF open-source immutable container operating system (continuation of CoreOS Container Linux) featuring atomic A/B OS updates, Ignition declarative provisioning, and minimal attack surface.

- **[Argo CD (`argoproj/argo-cd`) & Flux CD (`fluxcd/flux2`)](https://github.com)**  
  CNCF graduated declarative GitOps continuous delivery engines continuously synchronizing multi-cluster Kubernetes manifests, Helm charts, and Kustomize overlays with Git repositories.

- **[Cilium (`cilium/cilium`)](https://github.com)**  
  CNCF graduated eBPF-based networking, observability, and security CNI replacing `kube-proxy` with high-speed kernel routing, L7 network policies, BGP control plane, and Hubble flow visibility.

- **[Longhorn (`longhorn/longhorn`) & Rook-Ceph (`rook/rook`)](https://github.com)**  
  CNCF open-source cloud-native distributed block, file, and object storage engines bringing resilient, replicated persistent volumes and snapshots to on-premises Kubernetes clusters.

- **[KubeVirt (`kubevirt/kubevirt`)](https://github.com)**  
  CNCF open-source virtualization extension enabling enterprises to run and manage legacy KVM virtual machines side-by-side with containers inside Kubernetes (powering OpenShift Virtualization and Harvester).

- **[Harvester (`harvester/harvester`)](https://github.com)**  
  Modern open-source Hyperconverged Infrastructure (HCI) solution built on Kubernetes, KubeVirt, and Longhorn as an open alternative to VMware vSphere for hosting K8s clusters and VMs.

- **[Kyverno (`kyverno/kyverno`) & OPA Gatekeeper (`open-policy-agent/gatekeeper`)](https://github.com)**
