# Helm Commons

`helm-commons` es una colección de charts de Helm curada y mantenida por Kaidewu. Estos charts están diseñados para simplificar el despliegue de aplicaciones y utilidades comunes en clústeres de Kubernetes.

## 🚀 Uso

[Helm](https://helm.sh) debe estar instalado para usar los charts. Por favor, consulta la [documentación](https://helm.sh/docs/) de Helm para comenzar.

Una vez que Helm esté configurado correctamente, agrega el repositorio de la siguiente manera:

```shell
helm repo add helm-commons https://kaidewu.github.io/helm-commons
```

Luego puedes ejecutar `helm search repo helm-commons` para ver los charts disponibles.

## 📦 Charts Disponibles

| Chart                                     | Descripción                                                                              | Versión |
| ----------------------------------------- | ---------------------------------------------------------------------------------------- | ------- |
| [cloudflared](../helm/charts/cloudflared) | Despliegue de un túnel gestionado remotamente que ya ha sido aprovisionado en Cloudflare | 0.1.2   |
| [metallb](../helm/charts/metallb)         | Un chart de Helm para MetalLB LoadBalancer                                               | 1.0.0   |
| [pihole](../helm/charts/pihole)           | Instala Pi-hole en Kubernetes                                                            | 2.34.0  |
| [postgres](../helm/charts/postgres)       | Un chart de Helm para PostgreSQL                                                         | 1.0.0   |
| [redis](../helm/charts/redis)             | Chart de Redis ligero optimizado para K3s                                                | 0.1.0   |

## 🛠 Instalación

Para instalar un chart, ejecuta:

```shell
helm install my-release helm-commons/<nombre-del-chart>
```

Por ejemplo, para instalar `cloudflared`:

```shell
helm install cloudflared helm-commons/cloudflared
```

## 📄 Documentación

- [English (Principal)](../README.md)
- [Español](README_es.md)

## 🤝 Contribuciones

¡Las contribuciones son bienvenidas! Por favor, siéntete libre de enviar un Pull Request.
