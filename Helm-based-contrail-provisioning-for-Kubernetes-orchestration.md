## Helm

Helm is a tool that helps package, install and manage kubernetes applications. Good analogy would be apt/yum/brew tools 

### Terminologies in Helm
* Helm - manages charts
* Charts - pre-built packages with kubernetes resources
* Releases - Collection of kubernetes deployed to the cluster


## Advantages of deploying Contrail using helm

When Contrail resources are packaged as helm charts and deployed on a kubernetes cluster. It could potentially leverage helm's advantages like

1. Versioning deployments
2. packaging the charts
3. Deploy delete, upgrade and possibly rollback of kubernetes application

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


## Pre-requisites

The below installation guide assumes that you have already brought up a kubernetes cluster by following the standard instructions given by kubernetes project

## Software versions

Software version used in this installation guides are

| Software      | Versions   |
| ------------- | :--------: |
| Helm          | v2.5.1     |
| Kubernetes    | v1.7.0     |
| Docker        | 1.11.2     |
| Contrail      | 4.0.0.0-20 |

## Installation guide (Helm + Contrail)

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
/updateStrategy/type", "value": "RollingUpdate"}]' -n kube-system && kubectl set image ds/tiller-ds tiller=gcr.io/kubernetes-helm/
tiller:${HELM_VERSION} -n kube-system
    ```
* Initialize the helm client using the below command
	```bash
    helm init --client-only
    ```

* Edit the values.yaml file, please refer the [input to the values file section](#input-to-the-values-file) for more details on various variables defined
   ```bash
    cd ../helm
    vi contrail/values.yaml
   ```
* Install contrail charts using the below command
    ```bash
    helm install --name <deployment name> <path to chart>
    ```

## Input to the values file

| Input variable | Optional/Mandatory | default | Sample Values  |        Description          |
| ------ | :----------------: | :-----: | :------------: | :-------------------------: |
| contrailVersion | Mandatory | - | 4.0.0.0-20 | Version of the contrail software which needs to be installed |
| hostOs | Optional | ubuntu16.04 | centos7/ubuntu | host operating system distribution |
| containerOsRelease | Mandatory | - | ubuntu14.04/ubuntu16.04/centos7 | Contrail container release which you will be using for the setup |
| imageRepo | Optional | - | 10.84.5.71:5000 | The docker registry ip:port where you are hosting the contrail containers |
| global.controller_nodes |  Mandatory | - | 1.1.1.1 | List(yaml format list) of nodes where you would like the contrail-controller to be hosted |
| global.analyticsdb_nodes | Optional | - | 2.2.2.2 | If your analytics has to be on a different node than contrail-controller then provide your analytics node address |
| global.analytics_nodes | Optional | - | 3.3.3.3 | If your analyticsdb has to be on a different node than contrail-controller then provide your analyticsdb node address |
| global.cloud_orchestrator | Mandatory | - | kubernetes/openshift | Orchestrator for which contrail is being installed |
| webui.http_listen_port | Optional | 8080 | 8080 | insecure port for contrail webui |
| webui.https_listen_port | Optional | 8143 | 8143 | secure port for contrail webui |
| agent.vrouter_physical_interface | Mandatory | - | eth0 | Name of the compute interface on which the vhost0 needs to be swapped for the vrouter agent |
| controllerImageName | Optional | - | contrail-controller-ubuntu-16.04:4.0.0.0-20 | If docker registry is not set then give the full name of the controller docker image which is loaded locally |
| analyticsImageName | Optional | - | contrail-analytics-ubuntu-16.04:4.0.0.0-20 | If docker registry is not set then give the full name of the analytics docker image which is loaded locally |
| analyticsdbImageName | Optional | - | contrail-analyticsdb-ubuntu-16.04:4.0.0.0-20 | If docker registry is not set then give the full name of the analyticsdb docker image which is loaded locally |
| kubeManagerImageName | Optional | - | contrail-kube-manager-ubuntu-16.04:4.0.0.0-20 | If docker registry is not set then give the full name of the kubemanager docker image which is loaded locally |
| agentImageName | Optional | - | contrail-agent-ubuntu-16.04:4.0.0.0-20 | If docker registry is not set then give the full name of the agent docker image which is loaded locally |
| compilerImageName | Optional | - | contrail-vrouter-compiler-centos7:4.0.0.0-20 | If docker registry is not set then give the full name of the vrouter-compiler docker image which is loaded locally. This is only needed for centos host operating system |
| kubernetes_api_server | Optional | controller_ip | 10.84.18.8 | If contrail controller node is differnet then the k8s master node, then give the k8s api server ip |
| cluster_name | Optional | k8s-default | k8s-default | Name of the kubernetes cluster being provisioned |
| kubernetes_access_token | Mandatory | "" | qyzxkytry | Access token to connect to kubernetes API server |
| kubernetes_pod_subnets | Optional | 10.32.0.0/12 | 10.87.45.0/24 | Pod subnet for kubernetes cluster |
| kubernetes_service_subnets | Optional | 10.96.0.0/12 | 10.87.46.0/24 | Service subnet for kubernetes cluster, it should match exactly to --service-cluster-ip-range arg of kube-api-server |
| kubernetes_cluster_project | Optional | "{'domain': 'default-domain', 'project': 'default'}" | "{'domain': 'default-domain', 'project': 'default'}" | cluster project to be used by contrail for k8s cluster |
| kubernetes_public_fip_pool | Optional | "" | "{'domain': 'domain-name', 'project': 'project-name', 'network': 'network-name',     'name': 'fip-pool-name' }" | Kubernetes FloatingIpPool to be used for service/ingress for external access |

## Troubleshooting

## FAQ

#### What if you don't have a docker registry and you are working with locally loaded docker images?

```
In values.yaml file comment out the imageRepo variable and give the full image names respectively for the below variables.
controllerImageName
analyticsImageName
analyticsdbImageName
kubeManagerImageName
agentImageName
compilerImageName
```

#### How to get the kubernetes_access_token?

```
Execute the below command to get the secret name
kubectl get secret -n kube-system | grep default
<Sample output>
root@k8s-node-0:~# kubectl get secret -n kube-system | grep default
default-token-k3zjk                      kubernetes.io/service-account-token   3         1d


Execute the below command to get the token output, secret-name is the name of the secret which you got from the above command. In this case it is default-token-k3zjk
kubectl describe secret <secret-name> -n kube-system | grep token:
<sample output>
root@k8s-node-0:~# kubectl describe secret default-token-k3zjk -n kube-system | grep token:
token:          eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJrdWJlcm5ldGVzL3NlcnZpY2VhY2NvdW50Iiwia3ViZXJuZXRlcy5pby9zZXJ2aWNlYWNjb3VudC9uYW1lc3BhY2UiOiJrdWJlLXN5c3RlbSIsImt1YmVybmV0ZXMuaW8vc2VydmljZWFjY291bnQvc2VjcmV0Lm5hbWUiOiJkZWZhdWx0LXRva2VuLWszemprIiwia3ViZXJuZXRlcy5pby9zZXJ2aWNlYWNjb3VudC9zZXJ2aWNlLWFjY291bnQubmFtZSI6ImRlZmF1bHQiLCJrdWJlcm5ldGVzLmlvL3NlcnZpY2VhY2NvdW50L3NlcnZpY2UtYWNjb3VudC51aWQiOiJjYTI1NTliZi04NTQ2LTExZTctYTY5ZS0wMmQ5MmVkOTk0YzAiLCJzdWIiOiJzeXN0ZW06c2VydmljZWFjY291bnQ6a3ViZS1zeXN0ZW06ZGVmYXVsdCJ9.ejccedqWkI8qBrADC8H1wOTxQcEroCJ8MOfrmfqE9OZJQBrsO0DI-NmfiWeVMPhziW4DfIB_TeaG-S9tnp0vR3kjC4dEwyW5o8MQHMMOdAkF0XgzWYj8FJSRglUCXhbvXuPDoy-_BWYIGErOB_h5NAfobNf6IxwC8JJTpH8IAtfPJSyLKeJmK19kD3cul4p2Kgi1eRXUHXuuojEXtqgAV9o1FZt7n1GsypiaJ1ymPRJGMel9IEC91dfib1sZyJRpDYChcno9Y0YvZel4HYwR0SP4JemvK4zhwT-btIejicGztZsnq9jXoa8Q6vdbK5mxIrT8PGmWipOAkccX6TEFNg
```

## Refernces