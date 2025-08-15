This project deploys Prometheus and Grafana using the `kube-prometheus-stack` Helm chart (version 75.18.1), which provides a comprehensive monitoring solution for Kubernetes. The chart is sourced from the official Prometheus Community Helm repository (`https://prometheus-community.github.io/helm-charts`). Custom configuration values are specified in a `kube-prometheus-stack-values.yaml` file, allowing you to tailor settings such as persistence, service types, dashboards, and authentication.

To install or upgrade the stack, add the Helm repository and deploy with:

```sh
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm install prometheus-grafana prometheus-community/kube-prometheus-stack -f prometheus-grafana-values.yaml
```

This method ensures a reproducible and configurable deployment of Prometheus and Grafana, along with related monitoring components, on Kubernetes.
