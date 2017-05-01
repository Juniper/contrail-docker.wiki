This guide walk you through building container images using "make" command.

## Requirements on container build machine
* Docker-engine version 1.13.x or newer installed. Please refer https://docs.docker.com/engine/installation/
* ansible version 2.x installed - http://docs.ansible.com/ansible/intro_installation.html

## Make targets 
* make all: Build the container images and keep them in local docker - a "docker images" command will show them.
* make save: Build the container images and save them in location specified with CONTAINER_SAVE_LOCATION as tar.gz files
* make push: Build the container images and push them to the registry specified with CONTAINER_REGISTRY.

## Make command accept the following variables
* CONTAINER_REGISTRY: Docker registry url to which the containers may be uploaded when use "make push" (Mandatory when use "make push", otherwise not required). E.g CONTAINER_REGISTRY=10.84.34.155:5000
* CONTRAIL_VERSION: Contrail version (Mandatory). e.g CONTRAIL_VERSION=4.0.0.0-3017
* CONTRAIL_INSTALL_PACKAGE_CENTOS_TAR_URL: Optional centos contrail-install-packages tgz file url. This is only required when building centos yum repo container as of yet.
* CONTRAIL_INSTALL_PACKAGE_TAR_URL: This is contrail-install-packages tgz file url for ubuntu. Mandatory
 Both above TAR_URL support both http://, https://, and ssh:// urls - e.g http://10.84.5.120/github-build/mainline/3017/ubuntu-14-04/mitaka/contrail-install-packages_4.0.0.0-3017-mitaka.tgz -> this use http protocol to download this file
ssh://10.84.5.120/github-build/mainline/3017/ubuntu-14-04/mitaka/contrail-install-packages_4.0.0.0-3017-mitaka.tgz ->  this use scp to download this file.
* SSHPASS: ssh password for current user to connect to download the .tgz file - only required in case of ssh:// url for above *_TAR_URL
* CONTAINER_SAVE_LOCATION: A directory under which built containers are saved as tar.gz files. This is only required for "make save".
* OS: Operating system release code - ubuntu 14.04 - ubuntu14.04, ubuntu 16.04 - ubuntu16.04, centos 7.1 - centos7. This is Mandatory and if not specified use default ubuntu14.04
* CONTAINERS: this is a space separated list of containers to be built - if not specified it default to all containers. 
e.g make CONTAINERS="controller analyticsdb analytics" CONTAINER_SAVE_LOCATION=/opt/container_images/ save - this command will build controller, analytics and analyticsdb containers save it under /opt/container_images/

## Examples: 
* Below command build all containers and keep in the docker - docker images command will show them.

```
$ make CONTRAIL_VERSION=4.0.0.0-3017 CONTRAIL_INSTALL_PACKAGE_CENTOS_TAR_URL=http://10.84.5.120/github-build/mainline/3017/centos71/mitaka/contrail-install-packages_4.0.0.0-3017-mitaka.tgz CONTRAIL_INSTALL_PACKAGE_TAR_URL=http://10.84.5.120/github-build/mainline/3017/ubuntu-14-04/mitaka/contrail-install-packages_4.0.0.0-3017-mitaka.tgz OS=ubuntu14.04 all
```
* Below command build the container images for controller, analytics and analyticsdb and save them to /opt/container_images directory

```
$ make CONTAINERS="controller analyticsdb analytics" CONTRAIL_VERSION=4.0.0.0-3017 CONTRAIL_INSTALL_PACKAGE_CENTOS_TAR_URL=http://10.84.5.120/github-build/mainline/3017/centos71/mitaka/contrail-install-packages_4.0.0.0-3017-mitaka.tgz CONTRAIL_INSTALL_PACKAGE_TAR_URL=http://10.84.5.120/github-build/mainline/3017/ubuntu-14-04/mitaka/contrail-install-packages_4.0.0.0-3017-mitaka.tgz CONTAINER_SAVE_LOCATION=/opt/container_images OS=ubuntu14.04 save
```
* Below command build all container images  and push them to docker registry 10.84.34.155:5000

```
$ make CONTAINER_REGISTRY=10.84.34.155:5000 CONTRAIL_VERSION=4.0.0.0-3017 CONTRAIL_INSTALL_PACKAGE_CENTOS_TAR_URL=http://10.84.5.120/github-build/mainline/3017/centos71/mitaka/contrail-install-packages_4.0.0.0-3017-mitaka.tgz CONTRAIL_INSTALL_PACKAGE_TAR_URL=http://10.84.5.120/github-build/mainline/3017/ubuntu-14-04/mitaka/contrail-install-packages_4.0.0.0-3017-mitaka.tgz CONTAINER_SAVE_LOCATION=/opt/container_images OS=ubuntu14.04 push
```
* Below command use ssh:// url to get the contrail-install-packages tgz file and build all container images. the machine 10.84.5.120 is sshable with password of c0ntrail123 

```
$ make  CONTRAIL_VERSION=4.0.0.0-3017 CONTRAIL_INSTALL_PACKAGE_CENTOS_TAR_URL=ssh://10.84.5.120/github-build/mainline/3017/centos71/mitaka/contrail-install-packages_4.0.0.0-3017-mitaka.tgz CONTRAIL_INSTALL_PACKAGE_TAR_URL=ssh://10.84.5.120/github-build/mainline/3017/ubuntu-14-04/mitaka/contrail-install-packages_4.0.0.0-3017-mitaka.tgz CONTAINER_SAVE_LOCATION=/tmp/docker-save SSHPASS=c0ntrail123 OS=ubuntu14.04 all
```
