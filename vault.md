This project deploys HashiCorp Vault using the official `vault` Helm chart (version 0.27.0), providing secure secret management for Kubernetes workloads. The chart is sourced from the HashiCorp Helm repository (`https://helm.releases.hashicorp.com`). Custom configuration values are specified in a `vault-values.yaml` file, allowing you to configure storage backends, service types, authentication methods, and other Vault settings.

To install or upgrade Vault, add the Helm repository and deploy with:

```sh
helm repo add hashicorp https://helm.releases.hashicorp.com
helm repo update
helm install vault hashicorp/vault -f vault-values.yaml
```

This approach ensures a reproducible and configurable deployment of Vault for managing secrets and protecting sensitive data within your Kubernetes environment.

