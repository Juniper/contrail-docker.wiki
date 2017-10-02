## Helm

Helm is a tool that helps package, install and manage kubernetes applications. Good analogy would be apt/yum/brew tools 

### Terminologies in Helm
* Helm - manages charts
* Charts - pre-built packages with kubernetes resources
* Releases - Collection of kubernetes resources deployed to the cluster

___

## Software versions

Software version used in this installation guides are

| Software      | Versions   |
| ------------- | :--------: |
| Helm          | > v2.4.0     |
| Kubernetes    | v1.6 - v1.7 |
| Docker        | 1.11.0  - 1.13.0    |
| Contrail      | 4.0.1.0    |
___

## VM/Host requirement

1. RAM: 32 GB
2. vCPU: 8
3. Disk space: 150 GB
## Pre-requisites

1. Stop the firewall service and delete all the iptable rules
   * Comamnds for ubuntu 16.04 host OS
   ```bash
   sudo service ufw stop
   sudo iptables -F
   ```
   * Commands for centos7 host OS
   ```bash
   sudo service firewalld stop
   sudo iptables -F
   ```


2. Kubernetes cluster should be up and running. You can choose any method to install kubernetes.
   For quick installation steps, refer to [Quickstart steps in FAQ](#faqs)

3. Patch LivenessProbe and ReadinessProbe of kube-dns deployment using below commands
    ```bash
    kubectl patch deploy/kube-dns --type json  -p='[{"op": "replace", "path": "/spec/template/spec/containers/0/readinessProbe", "value": {"exec": {"command": ["wget", "-O", "-", "http://127.0.0.1:8081/readiness"]}}}]' -n kube-system
    ```
    ```bash
    kubectl patch deploy/kube-dns --type json  -p='[{"op": "replace", "path": "/spec/template/spec/containers/0/livenessProbe", "value": {"exec": {"command": ["wget", "-O", "-", "http://127.0.0.1:10054/healthcheck/kubedns"]}}}]' -n kube-system && kubectl patch deploy/kube-dns --type json  -p='[{"op": "replace", "path": "/spec/template/spec/containers/1/livenessProbe", "value": {"exec": {"command": ["wget", "-O", "-", "http://127.0.0.1:10054/healthcheck/dnsmasq"]}}}]' -n kube-system && kubectl patch deploy/kube-dns --type json  -p='[{"op": "replace", "path": "/spec/template/spec/containers/2/livenessProbe", "value": {"exec": {"command": ["wget", "-O", "-", "http://127.0.0.1:10054/metrics"]}}}]' -n kube-system
    ```
___

## Re-provisioning cluster

If you are re-provisioning (bringing up the contrail pods repetitively on the same kubernetes cluster), then you should make sure that
* Delete Previous configdb and analyticsdb from previous installation
   ```bash
   sudo rm -rf /var/lib/contrail*
   sudo rm -rf /var/lib/configdb*
   sudo rm -rf /var/lib/analyticsdb*
   ```
* Make sure vhost0 interface is not present on all your nodes. Rebooting is the easy way to remove the vhost0 interface
```
___
## Installation guide (Helm + Contrail)
* [Not for fresh installation] If you are re-provisioning contrail on the same setup, make sure that you have deleted previous configdb and analyticsdb data from previous installation
   ```bash
   sudo rm -rf /var/lib/contrail*
   sudo rm -rf /var/lib/configdb*
   sudo rm -rf /var/lib/analyticsdb*
   ```

* Download and Installing Helm  
	```bash
    export HELM_VERSION=v2.5.1
    export TMP_DIR=$(mktemp -d)
    curl -sSL https://storage.googleapis.com/kubernetes-helm/helm-${HELM_VERSION}-linux-amd64.tar.gz | tar -zxv --strip-components=1 -C ${TMP_DIR}
    sudo mv ${TMP_DIR}/helm /usr/local/bin/helm
    rm -rf ${TMP_DIR}
    ```
* Download contrail related charts and manifests. Ensure the correct version of contrail-docker tag is checked out
	```bash
    git clone https://github.com/Juniper/contrail-docker.git -b R4.0
    ```
* Installing helm's tiller pods with the right tiller version
	```bash
    cd contrail-docker/kubernetes/manifests
    kubectl create -f tiller.yaml
    kubectl patch ds/tiller-ds --type json   -p='[{"op": "replace", "path": "/spec/updateStrategy/type", "value": "RollingUpdate"}]' -n kube-system && kubectl set image ds/tiller-ds tiller=gcr.io/kubernetes-helm/tiller:${HELM_VERSION} -n kube-system
    ```
* Initialize the helm client using the below command
	```bash
    helm init --client-only
    ```

* Edit the values.yaml file, please refer the [input variable wiki](https://github.com/Juniper/contrail-docker/wiki/Definable-input-variables-while-provisioning-contrail-for-k8s) for more details on various variables which could be defined
   ```bash
    cd ../helm
    vi contrail/values.yaml
   ```
* Install contrail charts using the below command
    ```bash
    helm install --name <deployment name> <path to chart>
    ```

* Verifying contrail status on all contrail containers
Look for contrail pod name using the below command

    ```bash
    kubectl get pods -n kube-system
    contrail-analytics-9m545         1/1       Running   1          23h
    contrail-analyticsdb-cpdjn       1/1       Running   1          23h
    contrail-controller-gd5vl        1/1       Running   1          23h
    contrail-kube-manager-82fcq      1/1       Running   1          23h
    contrail-vrouter-agent-vwmbk     1/1       Running   1          23h
    ```

    Check the contrail-status for all the above pods, using below command
    ```bash
    kubectl exec -it <contrail-pod-name> -n kube-system -- contrail-status
    ```
___

## FAQ's

1. How to check if contrail pods are running?
``` console
#Use below command to list the contrail pods
kubectl get pods -n kube-system -o wide | grep contrail
```

2. What if you want to bring up contrail control plane pods on node other than kubernetes master?
``` console
#Label the node as opencontrail.org/controller=true using the below command
kubectl label node <node-name> opencontrail.org/controller=true

```

3. What if you have a locally loaded contrail container?
   Look for the image contrail name and tag using the below command
```console
sudo docker images | grep contrail-controller
contrail-controller-ubuntu16.04                          4.0.1.0-31          1cbed50707a7        3 days ago          1.614 GB
```
   Edit contrail/values.yaml file and change the respective image name under images with format `image-name:tag`. In the above output case it will be `contrail-controller-ubuntu16.04:4.0.1.0-31`. This has to be done before you do helm install
```console
images:
  controller: "docker.io/opencontrail/contrail-controller-ubuntu16.04:4.0.1."
```

4. Quickstart steps for bringing up kubernetes cluster with latest version
   * Comamnds for ubuntu 16.04 host OS
   ```console
   sudo apt-get install \
         apt-transport-https \
         ca-certificates \
         curl -y 

   curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -
   sudo bash -c 'cat <<EOF >/etc/apt/sources.list.d/kubernetes.list
   deb http://apt.kubernetes.io/ kubernetes-xenial main
   EOF'
   sudo apt-get update -y
   sudo apt-get install -y kubectl=1.7.4-00
   sudo apt-get install -y kubelet=1.7.4-00
   sudo apt-get install -y kubeadm=1.7.4-00
   sudo apt-get install -y docker-engine

   sudo kubeadm init --kubernetes-version v1.7.4
   
   mkdir -p $HOME/.kube
   sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
   sudo chown $(id -u):$(id -g) $HOME/.kube/config

   # If you have multi-node cluster then please copy paste the kubeadm join line 
   # on all the slave nodes from the stdout of sudo kubeadm init command. 
   # It looks like below
   sudo kubeadm join --token fd554a.97d239c2234d0de352 10.87.65.241:6443
   ```
   * Commands for centos7 host OS
   ```console
   sudo bash -c 'cat <<EOF > /etc/yum.repos.d/kubernetes.repo
   [kubernetes]
   name=Kubernetes
   baseurl=https://packages.cloud.google.com/yum/repos/kubernetes-el7-x86_64
   enabled=1
   gpgcheck=1
   repo_gpgcheck=1
   gpgkey=https://packages.cloud.google.com/yum/doc/yum-key.gpg
        https://packages.cloud.google.com/yum/doc/rpm-package-key.gpg
   EOF'

   sudo setenforce 0 || true

   yum install -y kubelet kubeadm kubectl docker
   systemctl enable docker && systemctl start docker
   systemctl enable kubelet && systemctl start kubelet

   echo 1 > /proc/sys/net/bridge/bridge-nf-call-iptables

   sudo kubeadm init --kubernetes-version v1.7.4
   
   mkdir -p $HOME/.kube
   sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
   sudo chown $(id -u):$(id -g) $HOME/.kube/config

   # If you have multi-node cluster then please copy paste the kubeadm join line 
   # on all the slave nodes from the stdout of sudo kubeadm init command. 
   # It looks like below
   sudo kubeadm join --token fd554a.97d239c2234d0de352 10.87.65.241:6443
   ```

5. How to delete the contrail stack?
```console
helm delete --purge contrail
```
___