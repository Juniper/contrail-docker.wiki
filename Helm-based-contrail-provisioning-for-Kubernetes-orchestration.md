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
3. Deloy delete, upgrade and possibly rollback of kubernetes application

### Contrail helm chart structure

``` bash
contrail/
├── Chart.yaml
├── templates
│   ├── agent.yaml
│   ├── analyticsdb.yaml
│   ├── analytics.yaml
│   ├── configmap.yaml
│   ├── contrailctl
│   │   ├── _agent.tpl
│   │   ├── _global.tpl
│   │   ├── _kubernetes.tpl
│   │   └── _webui.tpl
│   ├── controller.yaml
│   ├── kubemanager.yaml
│   └── NOTES.txt
└── values.yaml
```


## Pre-requisites

The below installation guide assumes that you have already brought up a kubernetes cluster by following the standard instructions given by kubernetes project

## Software versions

Software version used in this installation guides are

| Software      | Versions   |
| ------------- | :--------: |
| Helm          | v2.4.2     |
| Kubernetes    | v1.7.0     |
| Docker        | 1.11.2     |
| Contrail      | 4.0.0.0-20 |

## Installation guide (Helm + Contrail)

* Download Helm  
	* Use this [link](https://storage.googleapis.com/kubernetes-helm/helm-v2.4.2-linux-amd64.tar.gz) to downlod the helm client
	* Unpack it using the below command
		```bash
	    tar -zxvf helm-v2.4.2-linux-amd64.tgz
        mv linux-amd64/helm /usr/local/bin/helm
    	```
* Download contrail related charts and manifests
	```bash
    git clone https://github.com/Juniper/contrail-docker.git
    ```
* Installing helm's tiller pods
	```bash
    cd contrail-docker/kubernetes/manifests
    kubectl create -f tiller.yaml
    ```
* Initialize the helm client using the below command
	```bash
    helm init --client-only
    ```
* Create the clusterRoleBinding
	```bash
    kubectl create clusterrolebinding contrail-manager --clusterrole=cluster-admin --serviceaccount=kube-system:default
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

## Troubleshooting

## FAQ

## Refernces