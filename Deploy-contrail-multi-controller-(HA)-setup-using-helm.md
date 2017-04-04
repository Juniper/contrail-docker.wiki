See [Single-controller setup guide](https://github.com/Juniper/contrail-docker/wiki/Deploy-contrail-single-controller-setup-using-helm) for non-HA, single controller setup

## Recommendation
* Use ubuntu 16.04 based base hosts
* Use ubuntu 16.04 based containers (set osRelease as u16.04 within values.yaml which is default)
## Step 1: Setup all hosts
* Step docker on all containers with insecure registry in case you use insecure private registry
Follow [use insecure registry](https://github.com/Juniper/contrail-docker/wiki/Configure-docker-service-to-use-insecure-registry)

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
  * global.*_list - any controller_list, analytics_list, analyticsdb_list etc need to be udpated
  * set contrailHA to true
  * set hosts_entries as a dictionary of all controller hosts e.g {node11: 1.1.1.1, node12: 1.1.1.2, node13: 1.1.1.2}

## Step 8: Label nodes that run controllers as contrail.role=controller in kubernetes .
NOTE that you must label exactly those nodes which are there added in values.yaml as controller_list/analytics_list/analyticsdb_list. Currently we don't support running these containers in different nodes. helm install all controller, analytics, analyticsdb, kube-manager containers on nodes that have label contrail.role with value controller.

Run below commands on kubernetes master nodes - below example assumes we run controllers on node11, node12, and node13.

```
@master$ kubectl label nodes node1 contrail.role=controller
@master$ kubectl label nodes node2 contrail.role=controller
@master$ kubectl label nodes node3 contrail.role=controller

@master$ kubectl get nodes --show-labels
NAME            STATUS         AGE       LABELS
node1   Ready,master   8d        beta.kubernetes.io/arch=amd64,beta.kubernetes.io/os=linux,kubeadm.alpha.kubernetes.io/role=master,kubernetes.io/hostname=node1
node11   Ready       8d        beta.kubernetes.io/arch=amd64,beta.kubernetes.io/os=linux,contrail.role=controller,kubernetes.io/hostname=node11
node12   Ready       3d        beta.kubernetes.io/arch=amd64,beta.kubernetes.io/os=linux,contrail.role=controller,kubernetes.io/hostname=node12
node13   Ready       3d        beta.kubernetes.io/arch=amd64,beta.kubernetes.io/os=linux,contrail.role=controller,kubernetes.io/hostname=node13
node2   Ready          3d        beta.kubernetes.io/arch=amd64,beta.kubernetes.io/os=linux,kubernetes.io/hostname=node2
node3   Ready          3d        beta.kubernetes.io/arch=amd64,beta.kubernetes.io/os=linux,kubernetes.io/hostname=node3
```
## Step 9: deploy contrail chart - run helm deploy from the master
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

@master $ helm status ctl
LAST DEPLOYED: Sat Mar 25 22:09:51 2017
NAMESPACE: default
STATUS: DEPLOYED

RESOURCES:
==> v1/ConfigMap
NAME          DATA  AGE
ctl-contrail  5     3d

==> extensions/v1beta1/DaemonSet
NAME             DESIRED  CURRENT  READY  NODE-SELECTOR  AGE
ctl-controller   3        3        0      <none>         3d
ctl-analytics    3        3        0      <none>         3d
ctl-analyticsdb  3        3        0      <none>         3d
ctl-kubemanager  3        3        0      <none>         3d
ctl-agent        2        2        2      <none>         3d


NOTES:
Contrail controller and agent pod setup

@master $ kubectl get daemonset --all-namespaces
NAMESPACE     NAME              DESIRED   CURRENT   READY     NODE-SELECTOR   AGE
kube-system   ctl-agent         2         2         2         <none>          3d
kube-system   ctl-analytics     3         3         3         <none>          3d
kube-system   ctl-analyticsdb   3         3         3         <none>          3d
kube-system   ctl-controller    3         3         3         <none>          3d
kube-system   ctl-kubemanager   3         3         3         <none>          3d
kube-system   kube-proxy        6         6         6         <none>          8d

```

## Step 10: manage contrail using helm chart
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
