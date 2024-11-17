Welcome to the self-heal-infra wiki!

### Installing Prometheus on minikube fails
```
helm install prometheus prometheus-community/kube-prometheus-stack --namespace monitoring --create-namespace
...
Error: parse error at (kube-prometheus-stack/templates/prometheus/rules-1.14/prometheus.yaml:45): function "dig" not defined
```

To fix, upgrade helm version from "v3.4.2" to "v3.16.3" and re-try

`curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash `
 