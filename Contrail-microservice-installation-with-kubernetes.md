
* Re-image node to centos 7.4 :
``` 
/cs-shared/server-manager/client/server-manager reimage --server_id b2s99 centos-7.4
```

* Install git 
```
yum -y install epel-release 
yum -y install git ansible
```

* Clone contrail-ansible-deployer repo
```
git clone https://github.com/Juniper/contrail-ansible-deployer.git
cd contrail-ansible-deployer
```

* Edit config/instances.yaml and fill in appropriate values.
  Here is a sample file for 2 node kubernetes install.

```
provider_config:
  bms:
   ssh_pwd: c0ntrail123
   ssh_user: root
   ssh_public_key: /root/.ssh/id_rsa.pub
   ssh_private_key: /root/.ssh/id_rsa
   domainsuffix: local
instances:
  bms1:
   provider: bms
   roles:            # Optional.  If roles is not defined, all below roles will be created
      config_database:         # Optional.
      config:                  # Optional.
      control:                 # Optional.
      analytics_database:      # Optional.
      analytics:               # Optional.
      webui:                   # Optional.
      k8s_master:                   # Optional.
   ip: 10.84.22.26
  bms2:
   provider: bms
   roles:            # Optional.  If roles is not defined, all below roles will be created
     vrouter:         # Optional.
     k8s_node:                   # Optional.
   ip: 10.84.22.27
contrail_configuration:
  CONTAINER_REGISTRY: opencontrailnightly
  CONTRAIL_VERSION: latest
```
* Install ansible if not installed:
yum install ansible

* Swap off: k8s assumes swap is disabled: 
swapoff -a

* There some problem with script so you need to install nettools(temp fix):
yum install net-tools -y

* Step 1:
ansible-playbook -i inventory/ playbooks/configure_instances.yml

* Step 2:
ansible-playbook -e orchestrator=kubernetes -i inventory/ playbooks/install_contrail.yml



Sample config/instances.yaml