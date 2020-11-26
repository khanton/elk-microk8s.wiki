# Requirement

Minimum instance: 16Gb ~100gb disk 4GPU

gc: e2-standart-4, n1-standart-4

aws: a1.2xlarge

hetzner: CX41, CPX41


OS: Ubuntu 19,20

# Install microk8s
```
sudo apt update
sudo apt install snapd
```
url: https://snapcraft.io/docs/installing-snap-on-ubuntu

# Install microk8s
```
sudo snap install microk8s --classic --channel=1.19
sudo usermod -a -G microk8s $USER
sudo chown -f -R $USER ~/.kube
```
Relogin for group change activation.

url: https://microk8s.io/docs

# Setup microk8s
Check active
```
microk8s status --wait-ready
```
Deacivate services
```
microk8s disable ha-cluster
```
Activate services
```
microk8s enable dns ingress storage helm3
```
Microk8s ready to install looks like:
```
ubuntu@elk:~/elastic$ microk8s status
microk8s is running
high-availability: no
addons:
  enabled:
    dns                  # CoreDNS
    helm3                # Helm 3 - Kubernetes package manager
    ingress              # Ingress controller for external access
    storage              # Storage class; allocates storage from host directory
  disabled:
    ambassador           # Ambassador API Gateway and Ingress
    cilium               # SDN, fast with full network policy
    dashboard            # The Kubernetes dashboard
    fluentd              # Elasticsearch-Fluentd-Kibana logging and monitoring
    gpu                  # Automatic enablement of Nvidia CUDA
    ha-cluster           # Configure high availability on the current node
    helm                 # Helm 2 - the package manager for Kubernetes
    host-access          # Allow Pods connecting to Host services smoothly
    istio                # Core Istio service mesh services
    jaeger               # Kubernetes Jaeger operator with its simple config
    knative              # The Knative framework on Kubernetes.
    kubeflow             # Kubeflow for easy ML deployments
    linkerd              # Linkerd is a service mesh for Kubernetes and other frameworks
    metallb              # Loadbalancer for your Kubernetes cluster
    metrics-server       # K8s Metrics Server for API access to service metrics
    multus               # Multus CNI enables attaching multiple network interfaces to pods
    prometheus           # Prometheus operator for monitoring and logging
    rbac                 # Role-Based Access Control for authorisation
    registry             # Private image registry exposed on localhost:32000
``` 