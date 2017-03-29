## Recommendation
* Use ubuntu 16.04 based base hosts
* Use ubuntu 16.04 based containers (set osRelease as u16.04 within values.yaml which is default)
## Step 1: Setup all hosts
* Step docker on all containers with insecure registry in case you use insecure private registry
Follow [use insecure registry](https://github.com/Juniper/contrail-docker/wiki/Configure-docker-service-to-use-insecure-registry)
* Make sure /etc/hosts of the nodes have its own hostname added - it should be resolved. This will be added in the contrail-ansible code, but until then we need this setup.

This need to be done on **all nodes**
## Step 2: setup kubernetes
Follow [Setup Kubernetes wiki](https://github.com/Juniper/contrail-docker/wiki/Setup-basic-kubernetes-cluster) 
## Step 3: get contrail-docker code on master node
```
@master$ git clone git@github.com:Juniper/contrail-docker.git
```
## Step 4: Setup tiller as a pod in kubernetes
* Tiller manifest is there in contrail-docker/kubernetes/manifests/tiller.yaml, use kubectl from kubernetes master node to setup tiller
```
@master$ cd contrail-docker/kubernetes/manifests
@master$ kubectl create -f tiller.yaml
```
* Make sure tiller is running 
```
* See tiller-deploy is "Available" 
@master$ kubectl get deployments --all-namespaces
NAMESPACE     NAME             DESIRED   CURRENT   UP-TO-DATE   AVAILABLE   AGE
kube-system   kube-discovery   1         1         1            1           3d
kube-system   kube-dns         1         1         1            0           3d
kube-system   tiller-deploy    1         1         1            1           3d

@master$ kubectl get pods --all-namespaces | grep tiller
kube-system   tiller-deploy-753734934-p2lc6         1/1       Running             1          3d
```
## Step 5: install helm
* Download [helm binaries](https://kubernetes-helm.storage.googleapis.com/helm-canary-linux-amd64.tar.gz)
* Untar it and copy helm binary to your path - like /usr/local/bin

## Step 6: initialize helm
Run below command from kube master. 
```
@master $ helm init --client-only
```
Note that above command will not try to install tiller (because of --client-only). You can also use below command to install tiller, BUT helm install tiller on non-host network which need cni to be setup, and thus you cannot use helm to install contrail. So we do not want helm init to install tiller.

## Step 7: Create a custom values yaml file with your settings
 Refer kubernetes/helm/contrail/values.yaml. You may even update values.yaml file there, or can create a different yaml file and refer it when do helm deploy.

* Edit values.yaml (or any other name in your choice) and update below values (or more if you need any other configurations to be updated - refer values.yaml which is documented well with available configurations
  * contrailVersion - to required contrail version
  * imageRepo - docker registry 
  * global.*_list - any controller_list, analytics_list etc need to be udpated 

## Step 8: deploy contrail chart - run helm deploy from the master
```
$ helm install -f <path to custom configuration yaml file> --name <deployment name> <path to chart>
```

```
@master$ cd contrail-docker
@master$ helm install -f /root/contrail-values.yaml --name ctl kubernetes/helm/contrail 
```

Note: from above command, you may omit -f /root/contrail-values.yaml if you directly editing values.yaml file inside the chart i.e kubernetes/helm/contrail/

* Check the deployment
```
@master$ helm ls
NAME	REVISION	UPDATED                 	STATUS  	CHART         	NAMESPACE
ctl 	1      	Mon Mar 13 18:39:00 2017	DEPLOYED	contrail-0.1.0	default

@master $helm status ctl
LAST DEPLOYED: Mon Mar 13 18:39:00 2017
NAMESPACE: default
STATUS: DEPLOYED

RESOURCES:
==> v1/ConfigMap
NAME          DATA  AGE
ctl-contrail  5     59s

==> extensions/v1beta1/DaemonSet
NAME            DESIRED  CURRENT  READY  NODE-SELECTOR  AGE
ctl-agent       1        1        1      <none>         59s
ctl-controller  1        1        1      <none>         59s


NOTES:
Contrail controller and agent pod setup

@master $ kubectl get daemonset --all-namespaces
NAMESPACE     NAME             DESIRED   CURRENT   READY     NODE-SELECTOR   AGE
kube-system   ctl-agent        1         1         1         <none>          1m
kube-system   ctl-controller   1         1         1         <none>          1m
kube-system   kube-proxy       2         2         2         <none>          3d

```

## Step 9: Install contrail-kube-cni on all compute nodes
Note: This step will go away once we move to golang based cni plugin.

Get contrail-kube-cni rpm or deb packages and install it on all compute nodes.

## Step 9: manage contrail using helm chart
Once you deploy a chart, you can delete the deployment from kubernetes, you can upgrade it et (you cannot deploy that deployment again!!), Even you can rollback to a previous deployment

* Delete contrail deployment from kubernetes
```
@master$ helm delete contrail

@master$ helm ls

@master$ kubectl get daemonset --all-namespaces
NAMESPACE     NAME             DESIRED   CURRENT   READY     NODE-SELECTOR   AGE
kube-system   kube-proxy       2         2         2         <none>          3d

```

* Upgrade (or just redeploy) contrail deployment (you cannot use helm deploy to deploy it again!). Note that helm ls shows the REVISION incremented by one (so deployment revision #2)
```
@master$ helm upgrade -f /root/helm-values/contrail.yml ctl contrail

@master$ helm ls
NAME	REVISION	UPDATED                 	STATUS  	CHART         	NAMESPACE
ctl 	2      	Mon Mar 13 18:39:00 2017	DEPLOYED	contrail-0.1.0	default
```

* Rollback to previous version
```
@master$ helm rollback ctl 1
Rollback was a success! Happy Helming!
```
## Reference
* [Install helm](https://github.com/kubernetes/helm/blob/master/docs/install.md)
* [Using helm](https://github.com/kubernetes/helm/blob/master/docs/using_helm.md)
