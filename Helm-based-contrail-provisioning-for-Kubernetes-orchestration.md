## Helm

Helm is a tool that helps package, install and manage kubernetes applications. Good analogy would be apt/yum/brew tools 

### Terminologies in Helm
* Helm - manages charts
* Charts - pre-built packages with kubernetes resources
* Releases - Collection of kubernetes deployed to the cluster
___

## Advantages of deploying Contrail using helm

When Contrail resources are packaged as helm charts and deployed on a kubernetes cluster. It could potentially leverage helm's advantages like

1. Versioning deployments
2. packaging the charts
3. Deploy delete, upgrade and possibly rollback of kubernetes application

___
### Contrail helm chart structure

``` bash
contrail/
|-- Chart.yaml
|-- templates
|   |-- agent-ds.yaml
|   |-- analyticsdb-ds.yaml
|   |-- analytics-ds.yaml
|   |-- contrail-cm.yaml
|   |-- contrailctl
|   |   |-- _agent.tpl
|   |   |-- _analyticsdb.tpl
|   |   |-- _analytics.tpl
|   |   |-- _check-input-conf.tpl
|   |   |-- common
|   |   |   |-- _cassandra.tpl
|   |   |   |-- _global.tpl
|   |   |   |-- _logport.tpl
|   |   |   `-- _rabbitmq.tpl
|   |   |-- _controller.tpl
|   |   `-- _kubernetes.tpl
|   |-- contrail-rbac.yaml
|   |-- controller-ds.yaml
|   |-- kubemanager-ds.yaml
|   `-- NOTES.txt
`-- values.yaml
```
___

## Pre-requisites

The below installation guide assumes that you have already brought up a kubernetes cluster by following the standard instructions given by kubernetes project

___

## Software versions

Software version used in this installation guides are

| Software      | Versions   |
| ------------- | :--------: |
| Helm          | v2.5.1     |
| Kubernetes    | v1.7.0     |
| Docker        | 1.11.2     |
| Contrail      | 4.0.0.0-20 |

___
## Installation guide (Helm + Contrail)

* Patch LivenessProbe and ReadinessProbe of kube-dns deployment using below command.
    ```console
    kubectl patch deploy/kube-dns --type json  -p='[{"op": "replace", "path": 
    "/spec/template/spec/containers/0/readiness", "value": {"exec": {"command": ["wget", "-O", "-",
    "http://127.0.0.1:8081/readiness"]}}}]' -n kube-system
    ```
    ```console
    kubectl patch deploy/kube-dns --type json  -p='[{"op": "replace", "path": 
    "/spec/template/spec/containers/0/livenessProbe", "value": {"exec": {"command":
    ["wget", "-O", "-", "http://127.0.0.1:10054/healthcheck/kubedns"]}}}]' -n kube-system && kubectl patch
    deploy/kube-dns --type json  -p='[{"op": "replace", "path": "/spec/template/spec/containers/1/livenessProbe",
    "value": {"exec": {"command": ["wget", "-O", "-", "http://127.0.0.1:10054/healthcheck/dnsmasq"]}}}]' -n kube-
    system && kubectl patch deploy/kube-dns --type json  -p='[{"op": "replace", "path":
    "/spec/template/spec/containers/2/livenessProbe", "value": {"exec": {"command": ["wget", "-O", "-",
    "http://127.0.0.1:10054/metrics"]}}}]' -n kube-system
    ```
* Download and Installing Helm  
	```bash
    export HELM_VERSION=v2.5.1
    export TMP_DIR=$(mktemp -d)
    curl -sSL https://storage.googleapis.com/kubernetes-helm/helm-${HELM_VERSION}-linux-amd64.tar.gz | tar -zxv --strip-components=1 -C ${TMP_DIR}
    sudo mv ${TMP_DIR}/helm /usr/local/bin/helm
    rm -rf ${TMP_DIR}
    ```
* Download contrail related charts and manifests
	```bash
    git clone https://github.com/Juniper/contrail-docker.git -b R4.0
    ```
* Installing helm's tiller pods with the right tiller version
	```bash
    cd contrail-docker/kubernetes/manifests
    kubectl create -f tiller.yaml
    kubectl patch ds/tiller-ds --type json   -p='[{"op": "replace", "path": "/spec
    /updateStrategy/type", "value": "RollingUpdate"}]' -n kube-system && kubectl set image ds/tiller-ds 
    tiller=gcr.io/kubernetes-helm/tiller:${HELM_VERSION} -n kube-system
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
___

## FAQ's

1. How to check if contrail pods are running?
``` console
Use below command to list the contrail pods
kubectl get pods -n kube-system -o wide | grep contrail
```

2. What if you want to bring up contrail control plane pods on node other than kubernetes master?
``` console
Label the node as opencontrail.org/controller=true using the below command
kubectl label node <node-name> opencontrail.org/controller=true

```

___