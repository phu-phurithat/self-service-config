# Helm Config Store

## Overview
This project provides a solution for storing configuration files for any service deployed with Helm. It helps manage, version, and back up configuration files independently from the services themselves.

## Features
- Centralized storage for Helm configuration files
- Version control for configuration changes
- Easy retrieval and restoration of configs

## Service Configuration Reference

This config store centralizes and versions configuration files for services deployed via Helm. Each service has its own values file and deployment guide:

- **Jenkins**
  - Config file: `jenkins-values.yaml`
  - Deployment guide: See [`jenkins.md`](./jenkins.md) for Helm installation and configuration details.

- **Loki**
  - Config file: `loki-values.yaml`
  - Deployment guide: See [`loki.md`](./loki.md) for Helm installation and configuration details.

- **Prometheus & Grafana**
  - Config file: `prometheus-grafana-values.yaml`
  - Deployment guide: See [`prometheus-grafana.md`](./prometheus-grafana.md) for Helm installation and configuration details.

- **Vault**
  - Config file: `vault-values.yaml`
  - Deployment guide: See [`vault.md`](./vault.md) for Helm installation and configuration details.

### How to Use

1. **Store**: Place each service’s values file in the config store.
2. **Version**: Track changes using your preferred version control system.
3. **Restore**: Follow the instructions in each service’s `.md` guide to redeploy with the stored values file.
