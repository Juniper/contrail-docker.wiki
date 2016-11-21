Run below commands to push local docker image to remote docker registry.

* Configure docker to use an insecure registry - this step is only required when we use http for docker registry.
  * In ubuntu trusty, edit the file /etc/default/docker and update DOCKER_OPTS e.g "DOCKER_OPTS='--insecure-registry  10.84.34.155:5000' "
  * After changing the configuration, restart docker ("service docker restart)
* Tag the image to be pushed by appending registry to the image name
  ```
  $ docker images
  REPOSITORY                                          TAG                 IMAGE ID            CREATED               SIZE
  contrail-controller                                 4.0.0.0-3011        8bd79c6e879a        7 hours ago           1.385 GB

  $ docker tag contrail-controller:4.0.0.0-3011 10.84.34.155:5000/contrail-controller:4.0.0.0-3011

  ```
* push the image to the registry

  ```
  $ docker push 10.84.34.155:5000/contrail-controller:4.0.0.0-3011
  ```
* One can verify the registry is updated with new image by listing all tags of the image 
  ```
  $ curl http://10.84.34.155:5000/v2/contrail-controller/tags/list

  {"name":"contrail-controller","tags":["4.0.0.0-3011","3.2.0.0-3004","3.2.0.0-3004-1","3.1.1.0-29"]}
  ```
