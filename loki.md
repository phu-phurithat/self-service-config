The Loki deployment in this project uses Helm for Kubernetes package management. The official Loki Helm chart repository (`https://grafana.github.io/helm-charts`) is utilized. Configuration values specific to the Loki deployment are defined in the `loki-values.yaml` file. This file includes custom settings such as storage, service type, and authentication, which are applied when installing or upgrading Loki via Helm. To use the repository and values file, add the Loki Helm repo and deploy Loki with:

```sh
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update
helm install loki grafana/loki -f loki-values.yaml
```

This method provides reproducible and configurable Loki deployments on Kubernetes.
