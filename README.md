# Helm Commons

`helm-commons` is a collection of Helm charts curated and maintained by Kaidewu. These charts are designed to simplify the deployment of common applications and utilities on Kubernetes clusters.

## 🚀 Usage

[Helm](https://helm.sh) must be installed to use the charts. Please refer to Helm's [documentation](https://helm.sh/docs/) to get started.

Once Helm is set up properly, add the repo as follows:

```shell
helm repo add helm-commons https://kaidewu.github.io/helm-commons
```

You can then run `helm search repo helm-commons` to see the charts.

## 📦 Available Charts

| Chart                                  | Description                                                                             | Version |
| -------------------------------------- | --------------------------------------------------------------------------------------- | ------- |
| [cloudflared](helm/charts/cloudflared) | Deployment of a remotely managed tunnel that has already been provisioned in Cloudflare | 0.1.2   |
| [metallb](helm/charts/metallb)         | A Helm chart for MetalLB LoadBalancer                                                   | 1.0.0   |
| [pihole](helm/charts/pihole)           | Installs Pi-hole in Kubernetes                                                          | 2.34.0  |
| [postgres](helm/charts/postgres)       | A Helm chart for PostgreSQL                                                             | 1.0.0   |
| [redis](helm/charts/redis)             | Lightweight Redis chart optimized for K3s                                               | 0.1.0   |

## 🛠 Installation

To install a chart, run:

```shell
helm install my-release helm-commons/<chart-name>
```

For example, to install `cloudflared`:

```shell
helm install cloudflared helm-commons/cloudflared
```

## 📄 Documentation

- [English (Main)](README.md)
- [Español](docs/README_es.md)

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.
