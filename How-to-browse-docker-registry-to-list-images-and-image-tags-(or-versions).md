This page guide through browsing a docker registry to list the images and image tags (versions of images)

* See the images there in docker registry using curl
```
$ curl http://10.84.34.155:5000/v2/_catalog
{"repositories":["contrail-agent","contrail-agent-liberty","contrail-agent-u14.04","contrail-agent-u16.04","contrail-analytics","contrail-analytics-liberty","contrail-analytics-u14.04","contrail-analyticsdb","contrail-analyticsdb-u14.04","contrail-apt-repo","contrail-control-liberty","contrail-controller","contrail-controller-liberty","contrail-controller-u14.04","contrail-controller-ubuntu-14.04","contrail-kube-manager","contrail-kube-manager-u14.04","contrail-kube-manager-u16.04","contrail-lb","contrail-lb-u14.04","contrail-mesos-manager-u14.04","contrail-mesos-manager-u16.04","contrail-repo-centos","contrail-repo-liberty","contrail-repo-ubuntu","vrouter-module-compiler-redhat7"]}

```

* See the versions for a specific image

```
$ curl http://10.84.34.155:5000/v2/contrail-agent-u14.04/tags/list
{"name":"contrail-agent-u14.04","tags":["4.0.0.0-3016"]}
```