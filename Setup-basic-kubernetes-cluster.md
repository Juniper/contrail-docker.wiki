* Install kubernetes on all nodes
```
apt-get update && apt-get install -y apt-transport-https curl
curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | apt-key add -
cat <<EOF > /etc/apt/sources.list.d/kubernetes.list
deb http://apt.kubernetes.io/ kubernetes-xenial main
EOF
apt-get update
# Install docker if you don't have it already.
apt-get install -y docker.io kubelet kubeadm kubectl kubernetes-cni
```
* run below command on master
```
kubeadm init
```
* From output of kubeadm init in step 2 something like this
```
kubeadm join --token=<token> <master-ip>
```
Now you can start create pods like below

* Run below commands from master
```
kubectl create -f contrail-controller.yaml
kubectl get pods -o wide --all-namespaces
```