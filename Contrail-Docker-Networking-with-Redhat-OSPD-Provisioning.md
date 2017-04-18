# Contrail with Redhat OSPD Provisioning
This Document explains how to bring up Contrail in a Redhat OSP-Director provisioning system manually.

# Contrail Networking Distribution and Repo Configuration
Contrail components - Contrail Controller, Contrail Analytics, Contrail AnalyticsDB are provided as Docker container images while Contrail vRouter and Contrail Neutron plugin are provided as rpm packages for easy integration.  

Follow [Docker Networking Distribution](https://github.com/Juniper/contrail-server-manager/wiki/Docker-Networking-Distribution:---Contents-and-Usage) and setup the necessary environment from Contrail Networking Distribution

# OSP-Director Overcloud
Spawn an `overcloud` stack with native openstack servicesusing OSP-Director provisioning i.e excluding contrail roles - Contrail vRouter and Contrail Neutron plugin.  
At the end of this step, A keystone server and Rabbitmq cluster should be active and working plus other services installed/provisioned by OSP-D.

# Bring up Contrail Docker Containers
Follow instructions specified in [Manually provisioning contrail networking docker](https://github.com/Juniper/contrail-server-manager/wiki/Manually-provisioning-contrail-networking-docker-container-package#table-of-contents) to bring up Contrail Docker containers  
1. Contrail Controller Docker  
2. Contrail Analytics Docker  
3. Contrail AnalyticsDB Docker

# OSP-Director Overcloud with Contrail
Update OSP-D heat templates with Contrail Controller/Analytics/AnalyticDB information and Scale up the `Overcloud` stack with contrail-neutron-plugin and contrail-vrouter information. 