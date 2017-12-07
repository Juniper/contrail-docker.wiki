## This Wiki Provides steps to provision Contrail Controller HA with Contrail pods replicated on 3 nodes. 

### Refer to the following Wiki to complete the prerequisites for each node:
[Provision Contrail CNI for Kubernetes](https://github.com/Juniper/contrail-docker/wiki/Provision-Contrail-CNI-for-Kubernetes)
___

### Two Yaml files for following topologies are proposed:

1. Contrail pods present on Kubernetes master and slave nodes
2. Contrail pods present only on slave nodes and Kubernetes master node hosting only Kubernetes pods

## Steps to provision Contrail with HA

1. Git Clone the contrail-docker repository
  ``` bash
  git clone https://github.com/Juniper/contrail-docker.git -b R4.0
  ```
2. Go to directory contrail-docker/kubernetes/manifests/
  ``` bash
  cd contrail-docker/kubernetes/manifests/
  ```
3.  Edit single yaml file using your favorite editor, in this case we are using vim
  * For ubuntu 16.04 host OS with Contrail pods on Kuberntes Master and Slave nodes
  ``` bash
  vim contrail-host-ubuntu-ha.yaml
  ```
  * For ubuntu 16.04 host OS with Contrail pods on Kuberntes slave nodes only
  ``` bash
  vim contrail-host-ubuntu-ha-independent-k8s.yaml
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
    config_nodes = 10.84.24.52,10.84.24.53,10.84.14.144
    controller_nodes = 10.84.24.52,10.84.24.53,10.84.14.144
    analytics_nodes = 10.84.24.52,10.84.24.53,10.84.14.144
    analyticsdb_nodes = 10.84.24.52,10.84.24.53,10.84.14.144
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
    api_server = 10.84.14.144
  kubernetes-agent-config: |-
    [AGENT]
  ```

5. Label slave nodes where you want to bring up Contrail pods with following label. In case of Contrail pods on master and slave nodes both, label 2 slave nodes. In case of Contrail pods only on slave nodes, label 3 slave nodes. 
``` console
Label the node as opencontrail.org/controller=true using the below command
kubectl label node <node-name> opencontrail.org/controller=true
```
6. On the nodes where Contrail controller is present, ensure that /etc/hosts has entries for all controller nodes.
 
7. [OPTIONAL] If it is Contrail pods on Kubernetes master setup and it is desired to run Contrail Agent on master,  then uncomment the below lines under contrail-agent daemonset
  ``` yaml
#tolerations:
#- key: node-role.kubernetes.io/master
#  operator: Exists
#  effect: NoSchedule
  ``` 
8. Deploy contrail using either of the below commands
  ``` bash
  kubectl apply -f contrail-host-ubuntu-ha.yaml
  ``` 
  OR
  ``` bash
  kubectl apply -f contrail-host-ubuntu-ha-independent-k8s.yaml
  ``` 
9. Verifying contrail status on all contrail containers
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