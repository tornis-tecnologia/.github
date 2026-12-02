# Tornis Tecnologia

We build and run search and observability platforms on **OpenSearch** and
**Kubernetes** — in our customers' own infrastructure, not in someone else's
cloud. Our commercial brand is **[VettorData](https://www.tornis.com.br)**:
installation, configuration and support.

### ⭐ VeloxSearch

**[VeloxSearch](https://github.com/tornis-tecnologia/veloxsearch-oss)** is our
open-source project: a self-hosted alternative to Amazon OpenSearch Service and
Elastic Cloud Enterprise, on
any Kubernetes cluster. Create, upgrade, back up and collect logs from a
browser. AGPL-3.0.

```bash
# an existing Kubernetes cluster
kubectl apply -f https://get.veloxsearch.ai/install.yml
# bare Linux servers (k3s HA + Longhorn + VeloxSearch)
curl -fsSLO https://get.veloxsearch.ai/install.sh && sudo bash install.sh install --peers <node2>,<node3>
```

| Repository | What it is |
| --- | --- |
| [veloxsearch-oss](https://github.com/tornis-tecnologia/veloxsearch-oss) | The control plane, web console and installers |
| [veloxsearch-registry](https://github.com/tornis-tecnologia/veloxsearch-registry) | Signed integration packages — ingest pipelines, index templates, dashboards, collector configs. Data, not code |

**Links:** [get.veloxsearch.ai](https://get.veloxsearch.ai) ·
[user guide](https://get.veloxsearch.ai/docs/en) ·
[Discussions](https://github.com/tornis-tecnologia/veloxsearch-oss/discussions) ·
[contributing](https://github.com/tornis-tecnologia/veloxsearch-oss/blob/develop/CONTRIBUTING.md)

*Em português: construímos e operamos plataformas de busca e observabilidade
com OpenSearch e Kubernetes na infraestrutura do cliente. O VeloxSearch é o
nosso projeto open source —
[leia o README em português](https://github.com/tornis-tecnologia/veloxsearch-oss/blob/develop/README.pt-BR.md).*
