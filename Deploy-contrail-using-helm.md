## Step 1 - setup kubernetes
Follow [Setup Kubernetes wiki](https://github.com/Juniper/contrail-docker/wiki/Setup-basic-kubernetes-cluster) 
## Step 2 - get contrail-docker code
```
git clone git@github.com:Juniper/contrail-docker.git
```
## Step 3 - Setup tiller as a pod in kubernetes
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
## Step 4 - install helm
* Download [helm binaries](https://kubernetes-helm.storage.googleapis.com/helm-canary-linux-amd64.tar.gz)
* Untar it and copy helm binary to your path - like /usr/local/bin

## Step 5 - initialize helm
Run below command from kube master. 
```
@master $ helm init --client-only
```
Note that above command will not try to install tiller (because of --client-only). You can also use below command to install tiller, BUT helm install tiller on non-host network which need cni to be setup, and thus you cannot use helm to install contrail. So we do not want helm init to install tiller.

## Step 6 - Create a custom values yaml file with your settings
 Refer kubernetes/helm/contrail/values.yaml. You may even update values.yaml file there, or can create a different yaml file and refer it when do helm deploy.

* Edit values.yaml (or any other name in your choice) and update below values (or more if you need any other configurations to be updated - refer values.yaml which is documented well with available configurations
  * contrailVersion - to required contrail version
  * imageRepo - docker registry 
  * global.*_list - any controller_list, analytics_list etc need to be udpated 

## Step 7 - deploy contrail chart - run helm deploy from the master
```
$ helm install -f <path to custom configuration yaml file> <deployment name> <path to chart>
```

```
@master$ cd contrail-docker
@master$ helm install -f /root/contrail-values.yaml contrail kubernetes/helm/contrail 
```

Note: from above command, you may omit -f /root/contrail-values.yaml if you directly editing values.yaml file inside the chart i.e kubernetes/helm/contrail/

* Check the deployment
```

```
## Step 7 - manage contrail using helm chart
Once you deploy a chart, you can delete the deployment from kubernetes, you can upgrade it et (you cannot deploy that deployment again!!), Even you can rollback to a previous deployment

* Delete contrail deployment from kubernetes
```
@master $helm delete contrail
```
## Reference
* [Install helm](https://github.com/kubernetes/helm/blob/master/docs/install.md)
* [Using helm](https://github.com/kubernetes/helm/blob/master/docs/using_helm.md)
