The Jenkins deployment in this project utilizes Helm for Kubernetes package management. The Helm repository used is typically the official Jenkins Helm chart repository (`https://charts.jenkins.io`). Configuration values specific to the Jenkins deployment are defined in the `jenkins-values.yaml` file. This file contains custom settings such as plugins, persistence, service type, and credentials, which are applied when installing or upgrading Jenkins via Helm. To use the repository and values file, add the Jenkins Helm repo and deploy Jenkins with:

```sh
helm repo add jenkins https://charts.jenkins.io
helm repo update
helm install jenkins jenkins/jenkins -f jenkins-values.yaml
```

This approach ensures reproducible and configurable Jenkins deployments on Kubernetes.
