<p align="center">
  <img src="assets/banner.svg" alt="Awesome Enterprise Kubernetes Platform — Multi-Cluster Management, Cluster API, GitOps, eBPF Networking & Immutable OS" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/badge/Kubernetes-Enterprise%20Ecosystem-326CE5?style=flat-square&logo=kubernetes&logoColor=white" alt="Kubernetes Enterprise Ecosystem" />
  <img src="https://img.shields.io/badge/CNCF-Cloud%20Native-0086FF?style=flat-square&logo=cncf&logoColor=white" alt="CNCF Cloud Native" />
  <img src="https://img.shields.io/badge/Updated-December%202026-10B981?style=flat-square" alt="Updated December 2026" />
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome Enterprise Kubernetes Platform

> **Curated List of Enterprise Kubernetes Platforms, Multi-Cluster Management Planes, SaaS/Commercial Products & Open-Source CNCF GitHub Projects**  
> *Focused on Multi-Cluster Kubernetes Management, Immutable Container Operating Systems, Cluster Lifecycle Automation (Cluster API), GitOps Continuous Delivery, eBPF Networking, Service Meshes, and Virtual Clusters.*

**Last updated: December 2026**

This repository tracks notable **SaaS/commercial enterprise Kubernetes platforms** (with transparent starting prices, free tier limits, and company scale) and **open-source Kubernetes GitHub projects** (sorted by GitHub_Stars). These platforms, distributions, and cloud-native control planes simplify deploying, upgrading, securing, and governing multi-cluster Kubernetes fleets across on-premises data centers, bare-metal servers, hybrid clouds, and edge environments—uniting centralized RBAC, declarative Cluster API lifecycle management, GitOps delivery, eBPF networking, and virtual clusters.

Whether you are a **Platform Engineer**, **Kubernetes Administrator**, **SRE**, or **Cloud Architect**, this guide helps you compare enterprise Kubernetes distributions, managed control planes, and open-source CNCF building blocks.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted & Commercial Platforms](#️-saas--hosted--commercial-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)
- [⚖️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

- **Estimated Market Size:** The core enterprise Kubernetes and container infrastructure software market is valued at approximately **$2.6B–$3.1B (2025–2026)**, while the broader global container management and application container market reaches **$7.9B–$9.6B**, growing at a **21%–24% CAGR** driven by AI/ML workloads, hybrid cloud, and platform engineering.
- **Market Structure:** The core orchestration and distribution layer is **moderately to highly concentrated** among hyperscalers (AWS, Google, Microsoft) and enterprise platform leaders (Red Hat, IBM, Oracle, VMware/Broadcom, SUSE), whereas the surrounding ecosystem (security, FinOps, observability, storage, and GitOps tooling) remains **highly fragmented** with hundreds of specialized vendors.

---

## ☁️ SaaS / Hosted & Commercial Platforms

*Sorted by **Company Size (Revenue / Valuation)** in descending order.*

| Platform | Description | Company Size (Revenue / Valuation) | Starting Price | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- | :--- |
| **[Amazon EKS & EKS Anywhere](https://amazon.com)** | Managed cloud and hybrid Kubernetes platform extending the Amazon EKS distribution onto on-premises VMware vSphere and bare-metal hardware with consistent tooling and AWS console visibility. | **~$638B+** annual revenue (Amazon) | **$0.10/cluster/hr** (~$73/mo control plane; **$0.60/hr** for Extended Support) | **No free tier** for EKS control plane ($0.10/hr applies to all clusters); new AWS accounts get **12-month Free Tier** for underlying EC2 `t2.micro`/`t3.micro` (750 hrs/mo). |
| **[Google Distributed Cloud (formerly Google Anthos)](https://google.com)** | Hybrid and multi-cloud Kubernetes platform uniting GKE Enterprise fleet management, Anthos Config Management, Cloud Service Mesh, and on-premises bare-metal/VMware runtimes. | **~$350B+** annual revenue (Alphabet / Google) | **$35/vCPU/mo** (GDC Connected, min 96 vCPUs) or **$0.03288/vCPU-hr** (~$24/vCPU/mo software-only) | **$74.40/mo Always Free GKE credit** (covers 1 Zonal cluster control plane) + **$300 / 90-day** GCP free trial credit (excludes GDC hardware contracts). |
| **[Red Hat OpenShift Container Platform](https://redhat.com)** | Industry-benchmark enterprise Kubernetes application platform bundling RHEL CoreOS, built-in CI/CD, OperatorHub, OVN-Kubernetes networking, virtualization (OpenShift Virtualization), and Advanced Cluster Management. | **~$62B+** annual revenue (IBM / Red Hat ~$6B+) | **$0.171/hr per 4 vCPUs** (managed ROSA/ARO) or **$0.076/hr per 4 vCPUs** (multi-year reserved) | **60-day free trial** (no-cost software evaluation for self-managed or OpenShift Dedicated; user provides own cloud/bare-metal infrastructure). |
| **[Oracle Red Hat OpenShift on OCI & Oracle Container Engine (OKE)](https://oracle.com)** | Enterprise hybrid cloud Kubernetes offering uniting certified Red Hat OpenShift deployments on Oracle Cloud Infrastructure (OCI) with managed OKE clusters and bare-metal performance. | **~$53B+** annual revenue (Oracle) | **$0/hr** control plane fee; worker nodes from **~$0.01/OCPU/hr** (Ampere A1) | **Always Free:** $0 control plane, up to **2 ARM OCPUs & 12 GB RAM** (Ampere A1), **2 AMD Micro VMs**, **200 GB** block storage; plus **$300 / 30-day** free trial credit. |
| **[VMware Tanzu Platform (Broadcom)](https://vmware.com)** | Enterprise Kubernetes and application delivery platform integrating vSphere Kubernetes Service (VKS), Tanzu Mission Control multi-cluster governance, and Spring/Cloud Foundry developer workflows. | **~$51B+** annual revenue (Broadcom) | **~$180–$260+/core/yr** (bundled in vSphere/VCF Foundation subscriptions) | **7-day free trial** (AWS Marketplace modular editions) or **60-day evaluation license** (via Broadcom/VMware partner portal, scoped to specific core/cluster counts). |
| **[Nutanix Kubernetes Platform (formerly D2iQ Kommander)](https://nutanix.com)** | Enterprise multi-cluster Kubernetes management suite providing fleet-wide policy governance, centralized observability, cost management, and standardized Cluster API provisioning. | **$2.85B** FY26 annual revenue (Nutanix) | **~$300+/core/yr** (per worker-node CPU core; Starter/Pro/Ultimate tiers) | **Hosted Browser Test Drive** (instant guided sandbox) or **time-limited PoC evaluation keys** via Nutanix sales for on-prem/hybrid clusters. |
| **[Spectro Cloud Palette](https://spectrocloud.com)** | Full-stack enterprise Kubernetes management platform modeling entire clusters—from OS and K8s to CNI, CSI, and service mesh—as declarative Cluster Profiles across cloud, data center, and edge. | **$1B** valuation (Series D, 2026) | **Metered per kCh (kilo-Core-hours)** (annual capacity commitments; lower rate for managed EKS/AKS/GKE vs. IaaS) | **Free Tier SaaS tenant** available upon registration (limited to small sandbox cluster/core capacity; exact cap configured per tenant). |
| **[Mirantis Kubernetes Engine (MKE)](https://mirantis.com)** | Enterprise container orchestration platform supporting both Kubernetes and Docker Swarm workloads with FIPS 140-3 validated cryptography, RBAC, and Mirantis Container Runtime. | **$625M** acquisition valuation (~$100M+ rev) | **$500/node/yr** (entry commercial tier for <50 nodes) | **Free evaluation trial** via Mirantis Launchpad supporting **up to 15 nodes** on user-provided VMs or bare metal. |
| **[SUSE Rancher Prime](https://suse.com)** | Enterprise-supported multi-cluster Kubernetes management platform providing centralized RBAC authentication, fleet GitOps, Longhorn storage, NeuVector security, and lifecycle control across any CNCF distribution. | **~$300M–$390M+** est. annual revenue (SUSE) | **~$2,000+/yr per 2-core / 4-vCPU block** (Standard support; partner-quoted) | **30-day free trial** (Rancher Developer Access / cloud marketplace); **Always Free** open-source Rancher Community Edition (unlimited clusters, community support only). |
| **[Platform9 Managed Kubernetes (PMK)](https://platform9.com)** | SaaS-managed hybrid Kubernetes control plane delivering zero-touch upgrades, 24/7 SLA monitoring, and bare-metal/VM cluster orchestration without requiring self-hosted management infrastructure. | **~$100M** funding (~$20M+ est. rev) | **$160/node/mo** (Growth plan, from **<$500/mo** up to 50 nodes / 2,000 vCPUs) | **Always Free (Freedom Plan):** Up to **3 clusters** and **20 nodes** (~800 vCPUs) with SaaS management plane & Slack/community support. |

---

## 🛠️ Open-Source GitHub Projects

*Sorted by **GitHub_Stars** in descending order. Click any Stars_Badge to view the repository's stargazers.*

- **[Kubernetes (`kubernetes/kubernetes`)](https://github.com/kubernetes/kubernetes)** [![GitHub_Stars](https://img.shields.io/github/stars/kubernetes/kubernetes?style=social&color=white)](https://github.com/kubernetes/kubernetes/stargazers)  
  The foundational CNCF graduated open-source container orchestration system automating deployment, scaling, and management of containerized applications across clusters.

- **[Istio (`istio/istio`)](https://github.com/istio/istio)** [![GitHub_Stars](https://img.shields.io/github/stars/istio/istio?style=social&color=white)](https://github.com/istio/istio/stargazers)  
  CNCF graduated open-source service mesh providing transparent mTLS encryption, traffic routing, observability, and zero-trust policy enforcement across Kubernetes clusters.

- **[K3s (`k3s-io/k3s`)](https://github.com/k3s-io/k3s)** [![GitHub_Stars](https://img.shields.io/github/stars/k3s-io/k3s?style=social&color=white)](https://github.com/k3s-io/k3s/stargazers)  
  CNCF sandbox lightweight, certified Kubernetes distribution packaged as a single <100MB binary ideal for edge locations, CI/CD, branch offices, and resource-constrained servers.

- **[Rancher (`rancher/rancher`)](https://github.com/rancher/rancher)** [![GitHub_Stars](https://img.shields.io/github/stars/rancher/rancher?style=social&color=white)](https://github.com/rancher/rancher/stargazers)  
  Flagship open-source multi-cluster Kubernetes management platform offering an intuitive web UI, centralized SSO/RBAC across clusters, Fleet GitOps, app catalogs, and cluster provisioning.

- **[Cilium (`cilium/cilium`)](https://github.com/cilium/cilium)** [![GitHub_Stars](https://img.shields.io/github/stars/cilium/cilium?style=social&color=white)](https://github.com/cilium/cilium/stargazers)  
  CNCF graduated eBPF-based networking, observability, and security CNI replacing `kube-proxy` with high-speed kernel routing, L7 network policies, BGP control plane, and Hubble flow visibility.

- **[Argo CD (`argoproj/argo-cd`)](https://github.com/argoproj/argo-cd)** [![GitHub_Stars](https://img.shields.io/github/stars/argoproj/argo-cd?style=social&color=white)](https://github.com/argoproj/argo-cd/stargazers)  
  CNCF graduated declarative GitOps continuous delivery engine continuously synchronizing multi-cluster Kubernetes manifests, Helm charts, and Kustomize overlays with Git repositories.

- **[KubeSphere (`kubesphere/kubesphere`)](https://github.com/kubesphere/kubesphere)** [![GitHub_Stars](https://img.shields.io/github/stars/kubesphere/kubesphere?style=social&color=white)](https://github.com/kubesphere/kubesphere/stargazers)  
  Distributed, multi-tenant open-source enterprise Kubernetes container platform featuring a rich web console, built-in DevOps pipelines, observability, app store, and multi-cluster federation.

- **[cert-manager (`cert-manager/cert-manager`)](https://github.com/cert-manager/cert-manager)** [![GitHub_Stars](https://img.shields.io/github/stars/cert-manager/cert-manager?style=social&color=white)](https://github.com/cert-manager/cert-manager/stargazers)  
  CNCF graduated X.509 certificate controller for Kubernetes automating issuance and renewal of TLS certificates from Let's Encrypt, HashiCorp Vault, Venafi, and internal CAs.

- **[Rook (`rook/rook`)](https://github.com/rook/rook)** [![GitHub_Stars](https://img.shields.io/github/stars/rook/rook?style=social&color=white)](https://github.com/rook/rook/stargazers)  
  CNCF graduated cloud-native storage orchestrator turning Ceph distributed block, file, and object storage into self-managing, self-healing Kubernetes services.

- **[Crossplane (`crossplane/crossplane`)](https://github.com/crossplane/crossplane)** [![GitHub_Stars](https://img.shields.io/github/stars/crossplane/crossplane?style=social&color=white)](https://github.com/crossplane/crossplane/stargazers)  
  CNCF incubating open-source control plane framework enabling platform teams to compose and provision cloud infrastructure and services using Kubernetes-native APIs.

- **[Talos Linux (`siderolabs/talos`)](https://github.com/siderolabs/talos)** [![GitHub_Stars](https://img.shields.io/github/stars/siderolabs/talos?style=social&color=white)](https://github.com/siderolabs/talos/stargazers)  
  Modern, immutable, minimal open-source Linux operating system engineered exclusively for Kubernetes—eliminating SSH and shells in favor of a declarative, mTLS-secured gRPC API.

- **[vCluster (`loft-sh/vcluster`)](https://github.com/loft-sh/vcluster)** [![GitHub_Stars](https://img.shields.io/github/stars/loft-sh/vcluster?style=social&color=white)](https://github.com/loft-sh/vcluster/stargazers)  
  Popular open-source virtual Kubernetes cluster engine running lightweight, fully isolated certified K8s control planes inside namespaces of a shared host cluster for multi-tenancy and cost reduction.

- **[Prometheus Operator (`prometheus-operator/prometheus-operator`)](https://github.com/prometheus-operator/prometheus-operator)** [![GitHub_Stars](https://img.shields.io/github/stars/prometheus-operator/prometheus-operator?style=social&color=white)](https://github.com/prometheus-operator/prometheus-operator/stargazers)  
  Kubernetes-native operator automating deployment, configuration, and lifecycle management of Prometheus monitoring instances, Alertmanager, and Thanos components.

- **[MicroK8s (`canonical/microk8s`)](https://github.com/canonical/microk8s)** [![GitHub_Stars](https://img.shields.io/github/stars/canonical/microk8s?style=social&color=white)](https://github.com/canonical/microk8s/stargazers)  
  Zero-ops, snap-packaged open-source upstream Kubernetes distribution from Canonical featuring one-command add-ons for DNS, Istio, Cilium, GPU support, and high-availability clustering.

- **[Flux CD (`fluxcd/flux2`)](https://github.com/fluxcd/flux2)** [![GitHub_Stars](https://img.shields.io/github/stars/fluxcd/flux2?style=social&color=white)](https://github.com/fluxcd/flux2/stargazers)  
  CNCF graduated open-source GitOps toolkit keeping Kubernetes clusters in sync with Git, OCI registries, and Helm repositories via modular controllers.

- **[Kyverno (`kyverno/kyverno`)](https://github.com/kyverno/kyverno)** [![GitHub_Stars](https://img.shields.io/github/stars/kyverno/kyverno?style=social&color=white)](https://github.com/kyverno/kyverno/stargazers)  
  CNCF incubating Kubernetes-native policy engine allowing platform teams to validate, mutate, generate, and verify container images and resources using YAML without learning a new language.

- **[Longhorn (`longhorn/longhorn`)](https://github.com/longhorn/longhorn)** [![GitHub_Stars](https://img.shields.io/github/stars/longhorn/longhorn?style=social&color=white)](https://github.com/longhorn/longhorn/stargazers)  
  CNCF incubating lightweight, reliable distributed block storage system for Kubernetes featuring snapshots, backups, and disaster recovery.

- **[KubeVirt (`kubevirt/kubevirt`)](https://github.com/kubevirt/kubevirt)** [![GitHub_Stars](https://img.shields.io/github/stars/kubevirt/kubevirt?style=social&color=white)](https://github.com/kubevirt/kubevirt/stargazers)  
  CNCF incubating virtualization extension enabling enterprises to run and manage legacy KVM virtual machines side-by-side with containers inside Kubernetes (powering OpenShift Virtualization and Harvester).

- **[Karmada (`karmada-io/karmada`)](https://github.com/karmada-io/karmada)** [![GitHub_Stars](https://img.shields.io/github/stars/karmada-io/karmada?style=social&color=white)](https://github.com/karmada-io/karmada/stargazers)  
  CNCF incubating multi-cloud and multi-cluster Kubernetes orchestration system enabling teams to schedule workloads, fail over, and propagate policies across heterogeneous clusters seamlessly.

- **[Harvester (`harvester/harvester`)](https://github.com/harvester/harvester)** [![GitHub_Stars](https://img.shields.io/github/stars/harvester/harvester?style=social&color=white)](https://github.com/harvester/harvester/stargazers)  
  Modern open-source Hyperconverged Infrastructure (HCI) solution built on Kubernetes, KubeVirt, and Longhorn as an open alternative to VMware vSphere for hosting K8s clusters and VMs.

- **[Cluster API (`kubernetes-sigs/cluster-api`)](https://github.com/kubernetes-sigs/cluster-api)** [![GitHub_Stars](https://img.shields.io/github/stars/kubernetes-sigs/cluster-api?style=social&color=white)](https://github.com/kubernetes-sigs/cluster-api/stargazers)  
  Official Kubernetes SIG open-source project bringing declarative, Kubernetes-style APIs to automate cluster creation, configuration, scaling, and zero-downtime upgrades across AWS, Azure, GCP, vSphere, and bare metal.

- **[OPA Gatekeeper (`open-policy-agent/gatekeeper`)](https://github.com/open-policy-agent/gatekeeper)** [![GitHub_Stars](https://img.shields.io/github/stars/open-policy-agent/gatekeeper?style=social&color=white)](https://github.com/open-policy-agent/gatekeeper/stargazers)  
  CNCF graduated policy controller for Kubernetes enforcing Rego-based admission policies, audit checks, and compliance guardrails across clusters.

- **[RKE2 (`rancher/rke2`)](https://github.com/rancher/rke2)** [![GitHub_Stars](https://img.shields.io/github/stars/rancher/rke2?style=social&color=white)](https://github.com/rancher/rke2/stargazers)  
  Security-hardened, CNCF-certified open-source Kubernetes distribution focusing on CIS Benchmark compliance, FIPS 140-2/140-3 readiness, and enterprise data center workloads.

- **[OKD (`okd-project/okd`)](https://github.com/okd-project/okd)** [![GitHub_Stars](https://img.shields.io/github/stars/okd-project/okd?style=social&color=white)](https://github.com/okd-project/okd/stargazers)  
  The upstream open-source community distribution of Kubernetes that powers Red Hat OpenShift, featuring Fedora CoreOS, integrated web console, Operators, and developer pipelines.

- **[Kamaji (`clastix/kamaji`)](https://github.com/clastix/kamaji)** [![GitHub_Stars](https://img.shields.io/github/stars/clastix/kamaji?style=social&color=white)](https://github.com/clastix/kamaji/stargazers)  
  Open-source hosted control-plane manager running dozens of tenant Kubernetes control planes as standard pods inside a single management cluster (open-source EKS/AKS/GKE architecture).

- **[Flatcar Container Linux (`flatcar/Flatcar`)](https://github.com/flatcar/Flatcar)** [![GitHub_Stars](https://img.shields.io/github/stars/flatcar/Flatcar?style=social&color=white)](https://github.com/flatcar/Flatcar/stargazers)  
  CNCF incubating immutable container operating system (continuation of CoreOS Container Linux) featuring atomic A/B OS updates, Ignition declarative provisioning, and minimal attack surface.

---

## 🤝 How to Contribute

Contributions are welcome! 🎉 Please open a Pull Request or Issue to add new enterprise Kubernetes platforms, update pricing/free-tier details, or keep open-source project descriptions accurate.

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Enterprise-Kubernetes-Platform&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Enterprise-Kubernetes-Platform&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Enterprise Kubernetes Platform**! 🙏  
If you found this curated list helpful:
- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** and contribute your favorite Kubernetes tools
- 📢 **Share** it with your platform engineering & SRE community
- ☕ **Buy me a coffee / Sponsor** on the [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)

---

## ⚖️ Disclaimer

Pricing, free tier limits, company valuations/revenues, and project metrics are compiled from publicly available sources as of December 2026 and are subject to change. Always verify current terms on each vendor's official website.
