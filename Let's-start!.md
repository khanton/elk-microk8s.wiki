# Requirement

Minimum instance: 16Gb ~100gb disk 4GPU
gc: e2-standart-4, n1-standart-4
aws: a1.2xlarge
hetzner: CX41, CPX41

Ubuntu 19,20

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
Re login for group change activation.