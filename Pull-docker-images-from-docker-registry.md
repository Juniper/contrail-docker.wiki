Here is the step by step guide to pull docker images from docker registry

* Follow https://github.com/Juniper/contrail-docker/wiki/Configure-docker-service-to-use-insecure-registry to configure docker with insecure registry

* Follow https://github.com/Juniper/contrail-docker/wiki/How-to-browse-docker-registry-to-list-images-and-image-tags-(or-versions) to list available images and versions

* Run below command to pull the image from registry - in this example, I use the registry 10.84.34.155:5000

```
$ docker pull 10.84.34.155:5000/contrail-agent-u14.04:4.0.0.0-3016
Trying to pull repository 10.84.34.155:5000/contrail-agent-u14.04 ... 
4.0.0.0-3016: Pulling from 10.84.34.155:5000/contrail-agent-u14.04
04c996abc244: Already exists 
d394d3da86fe: Already exists 
bac77aae22d4: Already exists 
b48b86b78e97: Already exists 
09b3dd842bf5: Already exists 
9907ca0be563: Already exists 
d48941c5b2e1: Already exists 
c92c8e33b7aa: Already exists 
386057579d45: Already exists 
b2f81dd948b1: Already exists 
e9e461094d31: Already exists 
a94a9d372902: Pull complete 
f34b553c987d: Pull complete 
53473badcb00: Pull complete 
715421de670f: Pull complete 
c45e075a385b: Pull complete 
650d026ce4e9: Pull complete 
bc514c397844: Pull complete 
Digest: sha256:532edc413202941c4cb29b4f40a5827f9b13bb342151e1a4ff34573cf3666034
Status: Downloaded newer image for 10.84.34.155:5000/contrail-agent-u14.04:4.0.0.0-3016

$ docker images | grep contrail-agent-u14.04
10.84.34.155:5000/contrail-agent-u14.04          4.0.0.0-3016        174b40ffa159        4 days ago          681 MB

```