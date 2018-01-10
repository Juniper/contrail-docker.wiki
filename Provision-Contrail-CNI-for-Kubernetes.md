## Supported Versions

| Software      | Versions   |
| ------------- | :--------: |
| Kubernetes    | v1.6 - v1.7   |
| Docker        | 1.11.0 - 1.12.0   |
| Operating System | Ubuntu 16.04.2, Centos7.3 |
| Centos Kernel | 3.10.0-514 |
| Ubuntu kernel | 4.4.0-62 |

___

## VM/Host requirement

1. RAM: 32 GB
2. vCPU: 8
3. Disk space: 150 GB

___

## Prerequisites

1. Stop the firewall service and delete all the iptable rules
   * Comamnds for ubuntu 16.04 host OS
   ```bash
   sudo service ufw stop
   sudo systemctl disable ufw
   sudo iptables -F
   ```
   * Commands for centos7 host OS
   ```bash
   sudo service firewalld stop
   sudo systemctl disable firewalld
   sudo iptables -F
   ```

3. Kubernetes cluster should be up and running. You can choose any method to install kubernetes.
   For quick installation steps, refer to [Quickstart steps in FAQ](#faqs)
  
4. Patch LivenessProbe and ReadinessProbe of kube-dns deployment using below commands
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

* Please ensure that linux header are preinstalled on all worker nodes (on Master node too incase you are planing to run Apps on the Master node) 
 ```bash
 For Ubuntu based install 
   sudo apt-get install linux-headers-$(uname -r)
 
 For Centos Based install (kernel headers) 
   sudo yum install "kernel-devel-uname-r == $(uname -r)"
````
 * Label Control Nodes, A user can label a node as a pure K8 control plane node (i.e. no vrouter agent or worker node capabilities will be installed on this node) using the below label 
    ```bash
        kubectl label nodes <node-name> opencontrail.org/controller=true
    ```


## Steps to provision contrail

1. Git Clone the contrail-docker repository
  ``` bash
  git clone https://github.com/Juniper/contrail-docker.git -b R4.1
  ```

2. Go to directory contrail-docker/kubernetes/manifests/
  ``` bash
  cd contrail-docker/kubernetes/manifests/
  ```

3. Edit single yaml file using your favorite editor, in this case we are using vim
  * For ubuntu 16.04 host OS
  ``` bash
  vim contrail-host-ubuntu.yaml
  ```
  * For centos 7 host OS
  ``` bash
  vim contrail-host-centos.yaml
  ```
4. Edit the below variables in configmap and change it according to your setup. Mandatory variables which has to be changed are: `config_nodes` `controller_nodes` `analytics_nodes` `analyticsdb_nodes` `api_server`. Please refer to [input variable wiki](https://github.com/Juniper/contrail-docker/wiki/Definable-input-variables-while-provisioning-contrail-for-k8s) for more details
  ``` yaml
  data:
  global-config: |-
    [GLOBAL]
    cloud_orchestrator = kubernetes
    sandesh_ssl_enable = False
    enable_config_service = True
    enable_control_service = True
    enable_webui_service = True
    introspect_ssl_enable = False
    config_nodes = "10.84.13.7"
    controller_nodes = 10.84.13.7
    analytics_nodes = 10.84.13.7
    analyticsdb_nodes = 10.84.13.7
    # For contrail 4.1.0.0, enable the below opscenter_ip option
    opscenter_ip = 10.84.13.7
  agent-config: |-
    [AGENT]
    compile_vrouter_module = True
    # Optional ctrl_data_network, if different from management
    # ctrl_data_network = "192.168.10.0/24"
  kubemanager-config: |-
    [KUBERNETES]
    cluster_name = k8s-default
    cluster_project = {'domain': 'default-domain', 'project': 'default'}
    cluster_network = {}
    service_subnets = 10.96.0.0/12
    pod_subnets = 10.32.0.0/12
    api_server = 10.84.13.7
  kubernetes-agent-config: |-
    [AGENT]
  ```
    ``` bash
  *** 
  If installing Contrail4.1, Please download the contrail-kubernetes package from Juniper website and upload the       docker images to your internal docker repo. Also update the single yaml file with the docker repo location.
  ***
  ``` 
5. [OPTIONAL] If it is a single node setup then uncomment the below lines under contrail-agent daemonset
  ``` yaml
#tolerations:
#- key: node-role.kubernetes.io/master
#  operator: Exists
#  effect: NoSchedule
  ``` 
6. Deploy contrail using the below command
  ``` bash
  kubectl apply -f contrail-host-ubuntu.yaml
  ``` 

7. Verifying contrail status on all contrail containers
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
  A one liner for above one would be
  ```bash
  for pod_name in `kubectl get pods -n kube-system -o wide | grep contrail | awk '{print $1}'`; do kubectl exec -it  $pod_name -n kube-system -- contrail-status ; done
  ```
___

## FAQ's

1. How to check if contrail pods are running?
``` console
Use below command to list the contrail pods
kubectl get pods -n kube-system -o wide | grep contrail
```

2. What if contrail-agent pod is not seen?
``` console
So this could be a case where you are having an all in one setup and you have forgot to uncomment the toleration (as mentioned in step5)
```

3. What if you want to bring up contrail control plane pods on node other than kubernetes master?
``` console
Label the node as opencontrail.org/controller=true using the below command
kubectl label node <node-name> opencontrail.org/controller=true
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

   sudo kubeadm init 
   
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

   yum install -y kubelet-1.7.4-0 kubeadm-1.7.4-0 kubectl-1.7.4-0 docker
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
kubectl delete -f contrail-host-ubuntu.yaml
```