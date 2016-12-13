There would be situations when one have to send/distribute a docker image there in a docker machine - in that situation one can save the docker image to a tar.gz file and distribute. 

This is a step by step guide to save an image from a docker node.

* Verify that the image you want to save is there in local docker node

```
$  docker images | grep contrail-kube-manager-u16.04
10.84.34.155:5000/contrail-kube-manager-u16.04   4.0.0.0-3016        d25f53797564        4 days ago          346.6 MB

```
*  Save the image to a tar.gz file

```
$  docker save 10.84.34.155:5000/contrail-analyticsdb-u14.04:4.0.0.0-3016 | gzip -c > contrail-analyticsdb-u14.04-4.0.0.0-3016.tar.gz

$ ls contrail-analyticsdb-u14.04-4.0.0.0-3016.tar.gz
contrail-analyticsdb-u14.04-4.0.0.0-3016.tar.gz

```