Platform Engineering Lab
Architecture, Implementation, and Validation
1. Project Overview

This project documents the design and implementation of an enterprise-inspired platform engineering laboratory built on self-hosted infrastructure.

The platform is designed to explore:

Infrastructure as Code
Kubernetes orchestration
Container networking
GitOps and application delivery
Identity integration
Platform observability
Disaster recovery
Cloud-native application modernization
Cloud Foundry migration patterns

The long-term objective is to reproduce and understand enterprise platform capabilities commonly found in managed Kubernetes environments and Cloud Foundry platforms.

2. Infrastructure Foundation

Virtualization platform: Proxmox VE

Infrastructure provisioning: HashiCorp Terraform

Terraform provider: BPG Proxmox

Operating system: Debian 12

Golden template: TPL-DEBIAN12-01

Infrastructure provisioning follows a template-based approach.

Terraform clones the Debian golden image and configures virtual machines using cloud-init.

Seven Linux virtual machines were successfully provisioned in a single Terraform deployment.

Deployment result:
Apply complete!
Resources: 14 added, 0 changed, 0 destroyed.

The deployment included seven virtual machines and seven cloud-init configuration resources.


3. Virtual Machine Architecture
VM	Function	vCPU	RAM
PLT-LNX-01	Linux identity testing	2	2 GB
PLT-LNX-02	Linux sandbox / Ansible	2	2 GB
PLT-AUT-01	Automation platform	4	4 GB
PLT-K3S-01	Kubernetes control plane	4	4 GB
PLT-K3S-02	Kubernetes worker	4	4 GB
PLT-K3S-03	Kubernetes worker	4	4 GB
PLT-K3S-04	Korifi-designated worker	4	4 GB

Additional infrastructure includes identity management, engineering, and AI platform services.

4. Kubernetes Platform

A four-node K3s cluster has been deployed using Debian 12 virtual machines.

Kubernetes version: v1.37.4+k3s1

Container runtime: containerd

Container networking: Cilium

Ingress controller: Traefik

Cluster architecture:

K3s Cluster
│
├── PLT-K3S-01
│   └── Control Plane
│
├── PLT-K3S-02
│   └── General Worker
│
├── PLT-K3S-03
│   └── General Worker
│
└── PLT-K3S-04
    └── Korifi-Designated Worker

All four nodes were validated as Ready.

5. Container Networking

Cilium provides Kubernetes networking.

The following capabilities have been implemented or validated:

Cilium CNI deployment
kube-proxy replacement enabled
Cilium Envoy components
Kubernetes internal DNS
Hubble observability
Hubble Relay
Hubble UI

Cilium version: 1.20.6

Cilium L2 announcements remain disabled pending a dedicated service-exposure design.

6. GitOps Platform

Argo CD has been installed.

Validated components include:

Application Controller
ApplicationSet Controller
Repository Server
API Server
Redis
Dex
Notifications Controller

All seven components were observed running without container restarts.

GitOps application deployment workflows remain a future implementation milestone.

7. Security and Identity

The platform includes:

Active Directory infrastructure
Dedicated automation accounts
Linux identity integration testing
cert-manager
Kubernetes node scheduling controls

A dedicated Korifi worker has been labeled:
workload=korifi

8. Persistent Storage

K3s uses the local-path StorageClass.

The following were validated:

Dynamic PVC provisioning
PersistentVolume creation
PVC binding
Successful pod scheduling

A 1 GiB test PVC was successfully bound.

The final file read/write validation should be recorded separately when completed.

9. Backup and Disaster Recovery

The K3s control plane uses a SQLite datastore.

A backup archive was created containing:
db/state.db
token

The backup was transferred from the control-plane VM to the engineering VM.

C:\Platform\Backups\K3s

The archive contents were inspected.

Outstanding disaster recovery activities:

Copy backup outside the Proxmox host.
Verify transferred archive integrity.
Perform a controlled restoration test.
Document recovery procedures.
10. Planned Platform Capabilities
Technology	Planned Purpose
Harbor	Private container registry
GitHub Actions	CI/CD automation
Temporal	Workflow orchestration
HashiCorp Vault	Secrets management
Prometheus + Grafana	Monitoring
Spring Boot	Enterprise application testing
MongoDB Community	Database platform
Korifi	Cloud Foundry compatibility testing

11. Application Modernization Objectives

The platform will support two separate application delivery tracks.

Kubernetes-native applications

### Application Delivery Architecture

```mermaid
flowchart TD
    A["GitHub"] --> B["CI Pipeline"]
    B --> C["Harbor Registry"]
    C --> D["Argo CD"]
    D --> E["Kubernetes"]
    E --> F["Spring Boot"]
    F --> G["MongoDB"]
```

Cloud Foundry migration experiments

CF CLI
  ↓
Korifi
  ↓
Kubernetes
  ↓
Application Workloads

These are target architectures, not completed application delivery pipelines.

12. Engineering Lessons Learned

Key lessons from the implementation include:

Terraform resource identity must be managed carefully to prevent accidental VM replacement.
Golden images improve provisioning consistency.
Cloud-init package installation and identity configuration require independent validation.
Active Directory integration depends on correct DNS and Kerberos configuration.
Kubernetes node readiness does not automatically validate application networking.
StorageClass availability must be distinguished from actual persistent volume provisioning.
Node labels and taints must be paired with application scheduling rules.
Infrastructure backups must include recovery-critical credentials and be stored outside the infrastructure being protected.