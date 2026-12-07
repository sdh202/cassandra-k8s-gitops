# Cassandra on Kubernetes: GitOps Lab

Local GitOps lab: a 3-node Apache Cassandra datacenter on [k3d](https://k3d.io). [Terraform](terraform/) installs cert-manager, [cass-operator](https://github.com/k8ssandra/cass-operator), and [Argo CD](https://argo-cd.readthedocs.io/). Argo CD then reconciles Cassandra and Prometheus/Grafana.

This is a **laptop-sized lab**, not a production cluster. It is meant to show GitOps for a stateful workload, operator lifecycle, and the gaps between “Synced in Argo CD” and “actually healthy.”

**Repo:** [github.com/sdh202/cassandra-k8s-gitops](https://github.com/sdh202/cassandra-k8s-gitops)

## Architecture

```mermaid
flowchart LR
  k3d[k3d script] --> tf[Terraform]
  tf --> cm[cert-manager]
  tf --> op[cass-operator]
  tf --> argocd[Argo CD]
  tf --> apps[kubectl apply Applications]
  git[Git repo] --> argocd
  argocd --> cassNS[cass-operator ns]
  argocd --> monNS[monitoring ns]
  cassNS --> dc[CassandraDatacenter dc1]
  dc --> pods[3 Cassandra pods / racks]
  pods --> sm[ServiceMonitor]
  sm --> prom[Prometheus]
  prom --> graf[Grafana sidecar]
  graf --> dash[Dashboard ConfigMap]
  prom --> rule[PrometheusRule: CassandraNodeDown]
```

| Layer | What runs |
| --- | --- |
| Cluster | k3d `cassandra-platform` — 1 server, 3 agents (`scripts/create-cluster.sh`) |
| Bootstrap | Terraform: cert-manager chart 1.16.2, cass-operator 0.67.2, Argo CD chart 7.7.16 |
| Workload | Cassandra 4.1.5, cluster `lab-cluster`, datacenter `dc1`, 3 racks |
| Observability | kube-prometheus-stack 65.8.1, values in `monitoring-values.yaml` |

k3d is still a script. Terraform assumes kube context `k3d-cassandra-platform` and does not create or destroy the cluster. Git is the source of truth for Cassandra (`cassandra/`) and the two Argo CD Applications (`argocd-apps/`).

## Repo layout

```
terraform/             # Helm installs + seeds the Argo CD Applications
  providers.tf         # kubernetes + helm against k3d-cassandra-platform
  main.tf              # cert-manager, cass-operator, argo-cd, kubectl apply
argocd-apps/
  cassandra-app.yaml   # syncs path cassandra/ from this repo
  monitoring-app.yaml  # Helm: kube-prometheus-stack + this repo's values
cassandra/
  dc1.yaml             # CassandraDatacenter CR
  service-monitor.yaml # Prometheus scrape of the metrics port
  alert-rules.yaml     # CassandraNodeDown
  grafana-dashboard-configmap.yaml
monitoring-values.yaml
scripts/create-cluster.sh
docs/incidents.md
```

## Bootstrap

Prereqs: Docker, k3d, kubectl, Terraform >= 1.5.

```bash
# 1. Cluster (Terraform does not create this)
./scripts/create-cluster.sh

# 2. Control plane + Argo CD Applications
cd terraform
terraform init
terraform apply
```

`terraform apply` installs three Helm releases, then `kubectl apply`s both Applications. Argo CD syncs them with prune and self-heal.

| Release | Chart | Version |
| --- | --- | --- |
| cert-manager | jetstack/cert-manager (`installCRDs=true`) | 1.16.2 |
| cass-operator | k8ssandra/cass-operator | 0.67.2 |
| argo-cd | argo-cd (`crds.install=true`) | 7.7.16 |

An earlier manual bring-up used cert-manager **v1.21.2** and a raw Argo CD manifest with server-side apply. That path is in [docs/incidents.md](docs/incidents.md). The repo’s current bootstrap is the Terraform above, which pins cert-manager **1.16.2**.

## Verify

```bash
# Cassandra: 3 Ready pods, one per rack
kubectl get pods -n cass-operator -l cassandra.datastax.com/cluster=lab-cluster
kubectl get cassandradatacenter -n cass-operator

# Optional: nodetool from a pod
kubectl exec -n cass-operator lab-cluster-dc1-r1-sts-0 -c cassandra -- nodetool status

# Argo CD
kubectl get applications -n argocd

# Prometheus + Grafana
kubectl get pods -n monitoring
kubectl -n monitoring port-forward svc/monitoring-stack-grafana 3000:80
```

Grafana: `http://localhost:3000` — user `admin`, password `admin` (lab only). The dashboard **Cassandra Cluster - DC1 Overview** is `cassandra/grafana-dashboard-configmap.yaml` (`grafana_dashboard: "1"`) so the Grafana sidecar can load it. No manual JSON import.

## What GitOps owns vs what it does not

**Terraform (re-run `apply` to change)**

- cert-manager, cass-operator, and Argo CD Helm releases
- First apply of the two Argo CD Applications (`local-exec`; later edits to those YAMLs are picked up when you apply again, and Argo reconciles their contents continuously)

**Argo CD (continuous)**

- `CassandraDatacenter` size, racks, storage, JVM heap
- ServiceMonitor (metrics port, 30s interval, metric keep-list) and PrometheusRule
- Grafana dashboard ConfigMap
- kube-prometheus-stack values: 2-day retention, cross-namespace ServiceMonitor discovery, admission webhooks off, Alertmanager and node-exporter off

**Still outside both**

- The k3d cluster itself (`scripts/create-cluster.sh`)

## Incidents

Three things broke during bring-up. They are the useful part of this repo:

1. Argo CD CRDs hit Kubernetes’ **256Ki annotation limit** → server-side apply.
2. kube-prometheus-stack CRDs, same limit → `ServerSideApply=true` and `Replace=true` on the Application.
3. Prometheus pods never appeared while Argo CD said **Synced/Healthy** → Prometheus operator reconcile was stuck; restarting the operator pod unblocked it.

`ServerSideApply` and `Replace` were the monitoring-app workaround for (2). They are **off** now (`CreateNamespace=true` only) after a `terminatingReplicas` schema error on server-side apply.

Details: [docs/incidents.md](docs/incidents.md).

## Scope and non-goals

- No backups, multi-DC, or authentication beyond the operator’s insecure management API.
- Alertmanager and node-exporter are off to keep the k3d node from paging itself to death.
- Terraform state is local (gitignored). This is not a remote backend.
- Helm values in git are lab defaults (short retention, small memory). Do not copy the Grafana password into anything real.
