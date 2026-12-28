# How Kubernetes Works: From YAML to a Running Application

> A beginner-friendly walkthrough using my **Platform Engineering Lab** as the reference architecture.
>
> **Scope:** This explains the Kubernetes request-to-runtime lifecycle. Example application resources are illustrative, not claims of deployed workloads.

## 1. My lab at a glance

| Layer | Implementation | Status |
|---|---|---|
| Virtualization | Proxmox (`PLT-FABRIC-01`) | Operational |
| Provisioning | Terraform + Debian golden template | Implemented |
| Management | `PLT-AUT-01` with `kubectl` | Operational |
| Kubernetes | Four-node Debian 12 K3s cluster | Operational |
| Control plane | `PLT-K3S-01`, SQLite datastore | Operational |
| Workers | `PLT-K3S-02`, `PLT-K3S-03`, `PLT-K3S-04` | Ready |
| Networking | Cilium, kube-proxy replacement | Operational |
| Ingress / DNS | Traefik / CoreDNS | Operational |
| Observability | Hubble Relay and UI | Operational |
| GitOps / certificates | Argo CD / cert-manager | Installed |
| Future applications | Harbor, Spring Boot, MongoDB, Korifi | Planned |

`PLT-K3S-04` is **designated** for future Korifi testing; Korifi is not installed yet.

```mermaid
flowchart TB
    P["Proxmox: PLT-FABRIC-01"]
    A["Automation: PLT-AUT-01<br/>kubectl / Helm"]
    subgraph K["K3s Cluster"]
      CP["PLT-K3S-01<br/>Control plane + SQLite"]
      W2["PLT-K3S-02<br/>Worker"]
      W3["PLT-K3S-03<br/>Worker"]
      W4["PLT-K3S-04<br/>Korifi-designated worker"]
    end
    P --> CP
    P --> W2
    P --> W3
    P --> W4
    A -->|"Kubernetes API requests"| CP
    CP -.->|"Schedules and manages workloads"| W2
    CP -.-> W3
    CP -.-> W4
```

> **Diagram note:** These lines show logical management relationships, not physical network wiring or guaranteed pod placement.

## 2. The big idea: desired state vs. actual state

You describe **what should exist** in Kubernetes YAML. Kubernetes controllers repeatedly compare that **desired state** with the **actual state** and act to reduce differences. For example, if a Deployment requests two replicas and only one healthy Pod remains, Kubernetes works to restore the requested count.

## 3. From `kubectl apply` to running Pods

```mermaid
flowchart TD
    U["Engineer on PLT-AUT-01"] -->|"kubectl apply -f app.yaml"| API["Kubernetes API server<br/>PLT-K3S-01"]
    API --> CHECK["Authentication → Authorization → Admission"]
    CHECK -->|"Accepted request"| DB["Persist desired state<br/>K3s SQLite datastore"]
    DB --> DC["Deployment controller"]
    DC --> RS["ReplicaSet"]
    RS --> POD["Unscheduled Pods"]
    POD --> SCH["Scheduler chooses eligible node"]
    SCH --> KUB["Worker kubelet"]
    KUB --> RT["containerd starts containers"]
    KUB --> NET["Cilium connects Pod networking"]
    RT --> HEALTH["Readiness / liveness / startup checks"]
    NET --> SVC["Service routes to ready endpoints"]
    HEALTH --> SVC
    SVC --> INGRESS["Traefik exposes selected services"]
```

1. **Write YAML.** Common objects include `Deployment`, `Service`, `ConfigMap`, `Secret`, and `Ingress`.
2. **Submit it.** `kubectl apply -f app.yaml` sends a request to the Kubernetes API server.
3. **Validate access and policy.** The API server performs authentication, authorization and admission checks before accepting applicable requests.
4. **Store desired state.** In **this lab**, the K3s control-plane datastore is SQLite, **not etcd**. Other Kubernetes deployments may use etcd.
5. **Create workload objects.** The Deployment controller manages a ReplicaSet; the ReplicaSet controller manages Pods.
6. **Schedule Pods.** The scheduler selects an eligible node using resource requests and constraints such as taints/tolerations and affinity. It records the assignment; it does not directly start containers.
7. **Start containers.** The selected node's kubelet works with containerd, config/secret projections, and storage components to prepare and run the Pod.
8. **Connect networking.** Cilium provides Pod networking. **This lab uses Cilium kube-proxy replacement**, so generic diagrams that say “kube-proxy sets up Service rules” do not accurately describe this setup.
9. **Discover and expose services.** CoreDNS resolves cluster service names. Services provide stable access to selected Pods; Traefik handles configured ingress routes.
10. **Observe and reconcile.** Kubelet reports status; probes influence readiness and restarts. Controllers keep reconciling as Pods fail, replicas change or rollouts occur.

> **Important distinction:** A Service, Ingress, Secret or PVC is not automatically created by every Deployment. Create and configure the resources your application actually needs.

## 4. What happens if something fails?

```mermaid
flowchart LR
    D["Deployment: 2 desired replicas"] --> O["Controller observes actual Pods"]
    O --> Q{"2 available?"}
    Q -->|"Yes"| S["Maintain state"]
    Q -->|"No"| R["Create or replace missing Pod"]
    R --> N["Scheduler / kubelet start replacement"]
    N --> O
```

- **Container failure:** kubelet may restart a container according to the Pod's restart policy and probe results.
- **Pod deletion:** the ReplicaSet can create a replacement to meet the Deployment's desired replica count.
- **Node failure:** replacement Pods can be scheduled on healthy eligible nodes, subject to capacity, storage, and scheduling constraints. Recovery is not guaranteed if those requirements cannot be met.
- **GitOps drift:** Argo CD can reconcile resources it manages from Git; its installation alone does not mean applications are already managed by GitOps.

## 5. Mini example: a Deployment and Service

This is a **learning example**, not a record of an application currently deployed in the lab.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: demo-web
spec:
  replicas: 2
  selector:
    matchLabels:
      app: demo-web
  template:
    metadata:
      labels:
        app: demo-web
    spec:
      containers:
        - name: web
          image: nginx:stable
          ports:
            - containerPort: 80
          readinessProbe:
            httpGet:
              path: /
              port: 80
---
apiVersion: v1
kind: Service
metadata:
  name: demo-web
spec:
  selector:
    app: demo-web
  ports:
    - port: 80
      targetPort: 80
```

Save as `demo-web.yaml` and, **only if you intend to deploy this demo**, use:

```bash
kubectl apply -f demo-web.yaml
kubectl get deployments,replicasets,pods,services
kubectl describe deployment demo-web
kubectl get pods -o wide
```

Clean up the demo when finished:

```bash
kubectl delete -f demo-web.yaml
```

The example creates a ClusterIP Service by default. It does **not** create an external Ingress route.

## 6. Beginner glossary

| Term | Meaning |
|---|---|
| Control plane | API server and controllers that coordinate the cluster |
| Worker node | Machine where application Pods can run |
| Pod | Smallest deployable Kubernetes unit; contains one or more containers |
| Deployment | Declares desired replicas and rollout behavior |
| ReplicaSet | Maintains a specified number of matching Pods |
| Scheduler | Assigns unscheduled Pods to suitable nodes |
| Kubelet | Node agent that ensures assigned Pods are running |
| CNI | Plugin system for Pod networking; Cilium is used here |
| Service | Stable virtual access to a changing set of endpoints |
| Ingress | HTTP/HTTPS routing rules implemented by an ingress controller |
| GitOps | Reconciliation of declared application state from version-controlled configuration |

## 7. What is implemented vs. next?

**Validated foundation:** four Ready K3s nodes, Cilium, Traefik, CoreDNS, Hubble, Argo CD, cert-manager and local-path storage components running after the host RAM upgrade.

**Still to build or validate:** Harbor registry, Spring Boot/MongoDB application delivery, Korifi workloads, end-to-end GitOps deployment, and an isolated datastore restore test.

## 8. Further reading

- [Kubernetes components](https://kubernetes.io/docs/concepts/overview/components/)
- [Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Kubernetes API access control](https://kubernetes.io/docs/concepts/security/controlling-access/)
- [K3s datastore options](https://docs.k3s.io/datastore)
- [Cilium kube-proxy replacement](https://docs.cilium.io/en/stable/network/kubernetes/kubeproxy-free/)

---

**Documentation note:** This is a public-facing conceptual guide. Internal IP addresses, tokens, kubeconfig credentials and backup locations belong in private operational documentation.
