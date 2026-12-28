# Platform Engineering Lab
## Engineering Decisions & Architecture FAQ

This document captures the architectural decisions, trade-offs,
and engineering lessons learned while building an enterprise-inspired
platform engineering laboratory.

The objective is not simply to deploy technologies, but to understand
their operational characteristics, architectural implications,
and suitability for enterprise environments.

---

## 1. Why did I choose K3s instead of kubeadm?

**Decision:** K3s was selected for the initial Kubernetes platform.

**Rationale:**

- Lower infrastructure overhead.
- Simplified Kubernetes installation and lifecycle management.
- Suitable for resource-constrained laboratory environments.
- Supports standard Kubernetes workloads and APIs.
- Allows greater focus on networking, GitOps, automation,
  and application modernization.

**Trade-off:**

K3s abstracts some Kubernetes bootstrap and control-plane
configuration details that would be more visible when using kubeadm.

**Future consideration:**

Build a separate kubeadm-based cluster to compare operational
complexity, upgrades, networking, and recovery procedures.

---

## 2. How does Terraform manage the infrastructure lifecycle?

**Decision:** Terraform provisions Proxmox virtual machines using
a reusable Debian golden template.

**Implementation:**

- Proxmox API integration through the BPG Terraform provider.
- VM definitions managed using Terraform `for_each`.
- Cloud-init customization for initial provisioning.
- Infrastructure specifications maintained as code.

**Key lesson:**

Terraform tracks resources by their resource addresses in state.

Changing input variables for a single resource does not create
additional independent virtual machines.

The initial implementation demonstrated this when changing VM
variables caused the existing VM to be replaced.

The configuration was subsequently refactored to support multiple
VMs using `for_each`.

**Trade-off:**

Terraform provisions infrastructure but is not intended to replace
a complete operating-system configuration management solution.

**Future consideration:**

Integrate Ansible and GitHub Actions for repeatable post-provisioning
configuration.

---

## 3. Why did I select Cilium for Kubernetes networking?

**Decision:** Cilium provides container networking for the K3s cluster.

**Rationale:**

- eBPF-based networking capabilities.
- Kubernetes network policy support.
- Service networking and load-balancing capabilities.
- Integration with Hubble for network observability.
- Opportunity to explore enterprise networking concepts.

**Current implementation:**

- Cilium deployed through Helm.
- kube-proxy replacement enabled.
- Cilium Envoy components running.
- Hubble Relay and UI deployed.

**Trade-off:**

Cilium introduces additional networking configuration and
operational complexity compared with simpler CNI implementations.

**Future consideration:**

Evaluate Gateway API, network policies, and Cilium L2 announcements.

---

## 4. How does GitOps differ from traditional CI/CD?

**Decision:** Argo CD was selected as the Kubernetes GitOps platform.

**Traditional CI/CD:**

A pipeline may build an application and directly execute commands
against the target Kubernetes cluster.

**GitOps:**

Application configuration is maintained declaratively in Git.

Argo CD reconciles the Kubernetes environment against the
desired state stored in the repository.

**Target workflow:**

GitHub → GitHub Actions → Harbor → Kubernetes

GitHub → Argo CD → Kubernetes

**Benefits:**

- Version-controlled configuration.
- Auditable deployment changes.
- Reconciliation of configuration drift.
- Clear separation between build and deployment responsibilities.

**Current status:**

Argo CD is installed and operational.

End-to-end GitOps application deployment remains a planned milestone.

---

## 5. How would I approach migrating a PCF application to Kubernetes?

**Objective:** Evaluate application modernization from
Cloud Foundry / PCF to Kubernetes.

**Two migration approaches:**

### Kubernetes-Native Migration

- Containerize the application.
- Define Kubernetes Deployments and Services.
- Package application configuration using Helm.
- Configure ingress, secrets, and persistent storage.
- Deploy through GitOps.

### Cloud Foundry Compatibility

- Evaluate Korifi.
- Test CF CLI compatibility.
- Investigate buildpack-based application deployment.
- Compare `cf push` workflows against Kubernetes-native deployments.

**Trade-off:**

Kubernetes-native migration provides direct access to Kubernetes
capabilities but requires applications and deployment processes
to adapt to Kubernetes concepts.

Korifi provides an opportunity to evaluate Cloud Foundry-style
workflows on Kubernetes, but compatibility and project maintenance
must be assessed before considering production adoption.

**Current status:**

A dedicated Korifi-designated Kubernetes worker exists.

Korifi application deployment remains planned.

---

## 6. How would I recover the platform after infrastructure failure?

**Decision:** Establish recoverability before expanding the platform.

**Current implementation:**

- K3s control-plane SQLite datastore backed up.
- K3s server token included.
- Backup transferred outside the control-plane VM.
- Backup copied outside the Proxmox infrastructure.
- Archive integrity and SHA-256 checks validated.

**Recovery strategy:**

1. Restore the underlying Proxmox infrastructure.
2. Restore the Kubernetes control-plane datastore and server token.
3. Restore or recreate worker nodes.
4. Validate Kubernetes API availability.
5. Validate Cilium networking.
6. Validate cluster services and application workloads.
7. Reconcile GitOps-managed resources.

**Important limitation:**

Backup integrity has been validated, but a complete isolated
restoration test has not yet been performed.

**Future consideration:**

Implement automated backups and regularly test recovery procedures.

---

## 7. What is the most important engineering lesson?

The objective of platform engineering is not simply to install
and operate individual technologies.

It is to build infrastructure and platforms that are:

- Reproducible
- Secure
- Observable
- Recoverable
- Automated
- Maintainable
- Documented

Architectural decisions should be supported by measurable outcomes,
operational evidence, and an understanding of their trade-offs.