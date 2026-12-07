# Version pins

See [README.md](../README.md) for bootstrap commands and [incidents.md](incidents.md) for failures.

Current bootstrap is Terraform (`terraform/main.tf`):

| Component | Version |
| --- | --- |
| cert-manager chart | 1.16.2 |
| cass-operator chart | 0.67.2 |
| Argo CD chart | 7.7.16 |
| Cassandra | 4.1.5 |
| kube-prometheus-stack | 65.8.1 |
| k3d cluster | `cassandra-platform` (1 server, 3 agents, API 6550) |

The first manual install used cert-manager **v1.21.2** and an Argo CD manifest with server-side apply. That is not what `terraform apply` installs.
