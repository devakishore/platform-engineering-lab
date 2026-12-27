Platform Engineering Lab
Architecture, Implementation, and Validation
### 1. Project Overview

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

### 2. Infrastructure Foundation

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


### 3. Virtual Machine Architecture

```mermaid
flowchart TB
    PVE["PLT-FABRIC-01<br/>Proxmox Hypervisor"]
    TPL["TPL-DEBIAN12-01<br/>Golden Debian Template"]

    PVE --> TPL

    subgraph LINUX["Linux Administration"]
        LNX1["PLT-LNX-01<br/>IDN-ADM<br/>2 vCPU | 2 GB RAM"]
        LNX2["PLT-LNX-02<br/>SAN-ANS<br/>2 vCPU | 2 GB RAM"]
    end

    subgraph AUTOMATION["Platform Automation"]
        AUT["PLT-AUT-01<br/>AUT-RUN<br/>4 vCPU | 4 GB RAM"]
    end

    subgraph KUBERNETES["K3s Kubernetes Cluster"]
        K3S1["PLT-K3S-01<br/>KUB-CTR<br/>Control Plane"]
        K3S2["PLT-K3S-02<br/>KUB-WR1<br/>General Worker"]
        K3S3["PLT-K3S-03<br/>KUB-WR2<br/>General Worker"]
        K3S4["PLT-K3S-04<br/>KUB-KRF1<br/>Korifi Worker"]
    end

    TPL --> LNX1
    TPL --> LNX2
    TPL --> AUT
    TPL --> K3S1
    TPL --> K3S2
    TPL --> K3S3
    TPL --> K3S4

    K3S1 --- K3S2
    K3S1 --- K3S3
    K3S1 --- K3S4

    classDef hypervisor fill:#1F2937,color:#FFFFFF,stroke:#374151
    classDef template fill:#64748B,color:#FFFFFF,stroke:#475569
    classDef linux fill:#16A34A,color:#FFFFFF,stroke:#15803D
    classDef automation fill:#7C3AED,color:#FFFFFF,stroke:#6D28D9
    classDef kubernetes fill:#2563EB,color:#FFFFFF,stroke:#1D4ED8
    classDef korifi fill:#EA580C,color:#FFFFFF,stroke:#C2410C

    class PVE hypervisor
    class TPL template
    class LNX1,LNX2 linux
    class AUT automation
    class K3S1,K3S2,K3S3 kubernetes
    class K3S4 korifi
```

Additional infrastructure includes identity management, engineering, and AI platform services.

## 4. Kubernetes Platform

```mermaid
flowchart TB
    AUT["PLT-AUT-01<br/>Platform Automation<br/>kubectl / Helm / GitOps Management"]

    subgraph CLUSTER["K3s Kubernetes Cluster | v1.37.4+k3s1"]
        direction TB

        CP["PLT-K3S-01<br/>KUB-CTR<br/>Control Plane<br/>"]

        subgraph WORKERS["Kubernetes Worker Nodes"]
            direction LR
            W1["PLT-K3S-02<br/>KUB-WR1<br/>"]
            W2["PLT-K3S-03<br/>KUB-WR2<br/>"]
        end

        subgraph KORIFI["Korifi Migration Workload"]
            KRF["PLT-K3S-04<br/>KUB-KRF1<br/>"]
        end

        CNI["Cilium CNI<br/>eBPF Networking"]
        OBS["Hubble Relay + UI<br/>Network Observability"]
        ING["Traefik<br/>Ingress Controller"]
        GITOPS["Argo CD<br/>GitOps Controller"]
        CERT["cert-manager<br/>Certificate Management"]

        CP --> W1
        CP --> W2
        CP --> KRF

        CNI --- OBS
        CNI --- ING
        GITOPS --- CERT
    end

    AUT -->|"Kubernetes API"| CP

    classDef automation fill:#7C3AED,color:#FFFFFF,stroke:#6D28D9
    classDef control fill:#1D4ED8,color:#FFFFFF,stroke:#1E40AF
    classDef worker fill:#2563EB,color:#FFFFFF,stroke:#1D4ED8
    classDef korifi fill:#EA580C,color:#FFFFFF,stroke:#C2410C
    classDef networking fill:#0891B2,color:#FFFFFF,stroke:#0E7490
    classDef platform fill:#16A34A,color:#FFFFFF,stroke:#15803D

    class AUT automation
    class CP control
    class W1,W2 worker
    class KRF korifi
    class CNI,OBS,ING networking
    class GITOPS,CERT platform
```

## 5. Container Networking 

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

## 6. Gitops Platform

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

## 7. Security and Identity

The platform includes:

Active Directory infrastructure
Dedicated automation accounts
Linux identity integration testing
cert-manager
Kubernetes node scheduling controls

A dedicated Korifi worker has been labeled:
workload=korifi

## 8. Persistent Storage

K3s uses the local-path StorageClass.

The following were validated:

Dynamic PVC provisioning
PersistentVolume creation
PVC binding
Successful pod scheduling

A 1 GiB test PVC was successfully bound.

The final file read/write validation should be recorded separately when completed.

## 9. Backup and Disaster Recovery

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

## 10. Planned Platform Capabilities

The following technologies are planned for future implementation.

| Technology | Planned Purpose |
|---|---|
| Harbor | Private container registry |
| GitHub Actions | CI/CD automation |
| Temporal | Workflow orchestration |
| HashiCorp Vault | Secrets management |
| Prometheus + Grafana | Monitoring and observability |
| Spring Boot | Enterprise application testing |
| MongoDB Community | Database platform |
| Korifi | Cloud Foundry compatibility testing |

**Status:** Planned. These components are not yet fully implemented.

## 11. Application Modernization Objectives

The platform will support two separate application delivery tracks.

### 11.1 Kubernetes-Native Application Delivery

```mermaid
flowchart TD
    A["GitHub Repository"] --> B["GitHub Actions / CI Pipeline"]
    B -->|"Build and Push Image"| C["Harbor Registry"]
    C -.->|"Pull Container Image"| E["Kubernetes / K3s"]

    A -->|"GitOps Manifests"| D["Argo CD"]
    D -->|"Synchronize Desired State"| E

    E --> F["Spring Boot Application"]
    F -->|"Database Connection"| G["MongoDB"]
```

### 11.2 Cloud Foundry Migration Experiments

```mermaid
flowchart TD
    A["Cloud Foundry CLI"] -->|"cf push"| B["Korifi API"]
    B --> C["Korifi Controllers"]
    C --> D["Kubernetes / K3s"]
    D --> E["Application Workloads"]
```

### Implementation Status

**These are target architectures, not completed application delivery pipelines.**

The Kubernetes cluster and Argo CD foundation are operational. Harbor, Spring Boot, MongoDB, and Korifi application deployment remain planned milestones.

## 12. Engineering Lessons Learned

Key lessons from the implementation include:

Terraform resource identity must be managed carefully to prevent accidental VM replacement.
Golden images improve provisioning consistency.
Cloud-init package installation and identity configuration require independent validation.
Active Directory integration depends on correct DNS and Kerberos configuration.
Kubernetes node readiness does not automatically validate application networking.
StorageClass availability must be distinguished from actual persistent volume provisioning.
Node labels and taints must be paired with application scheduling rules.
Infrastructure backups must include recovery-critical credentials and be stored outside the infrastructure being protected.

### 13. Disaster Recovery Validation

- [x] K3s SQLite datastore backup created
- [x] K3s server token included
- [x] Backup transferred to engineering workstation
- [x] Backup copied outside Proxmox infrastructure
- [x] SHA-256 checksum verified
- [x] Backup archive integrity validated
- [ ] Isolated K3s datastore restoration tested