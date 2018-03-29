## Supported Versions

| Software      | Versions   |
| ------------- | :--------: |
| Kubernetes    | v1.7-v1.9   |
| Docker        | 1.12.0   |
| Operating System | Centos7.4 |
| Contrail      | v5.0 |

___

## VM/Host requirement

1. RAM: 32 GB
2. vCPU: 8
3. Disk space: 150 GB

___

This Wiki provides steps to provision Ingress for Kubernetes cluster with Contrail on AWS as cloud provider. On Kubernetes cluster, simply creating Ingress resource does not satisfy ingress. An Ingress controller is required. NGINX and Heptio provide Ingress controllers.



## Prerequisites 
Provision a Kubernetes cluster on AWS with AWS as cloud provider. Make sure Centos 7.4 is the OS for nodes. Google recommends KOPS to provision Kubernetes on AWS. 

[https://kubernetes.io/docs/getting-started-guides/kops/](https://kubernetes.io/docs/getting-started-guides/kops/)

### 1. Before deploying the cluster, edit config using "kops edit cluster":

1. Change image to CentOs using steps in this Wiki

      [   https://github.com/kubernetes/kops/blob/master/docs/images.md](   
          https://github.com/kubernetes/kops/blob/master/docs/images.md)

2. Edit cluster config prior to cluster update.
   * Do not provide networking plugin so that Contrail CNI can be provided. 
      ```
      networking:
         cni: {} 
      ```
   *  Set Kube API Server secure port to 6443.
      ```
      kubeAPIServer:
        securePort: 6443
      ```
   * Edit nonMasqueradeCIDR to match it with Contrail.
     ```
     nonMasqueradeCIDR: 10.96.0.0/12
     ```

### 2. Edit master and node config using "kops edit ig" and select appropriate machine type.
    machineType: m4.2xlarge

### 3. Create the cluster using KOPS CLI.

### 4. Make sure CentOS kernel is updates with security patched for Meltdown and Spectre.
    yum update -y
    reboot
    yum install -y kernel-headers
    yum install -y kernel-devel

## Contrail and Ingress Controller provisioning steps

1. Use instructions in the following Wiki to provision Contrail 5.0 using single yaml.

    [https://github.com/Juniper/contrail-container-builder](https://github.com/Juniper/contrail-container-builder)

   From Contrail UI (https://\<Contrail Controller IP\>:8143), for the vhost0 ports on worker nodes, under the "Advanced Options", uncheck "packet mode".
  
 2a. Provision NGINX Ingress controller using steps in the following Wiki. 

[https://github.com/kubernetes/ingress-nginx/tree/master/deploy](https://github.com/kubernetes/ingress-nginx/tree/master/deploy)

     1. Install “with RBAC Roles”
     2. Follow instructions for AWS as cloud provider
     3. Use L4 Yaml option for ELB provisioning

 2b. To provision Heptio Ingress controller instead, use steps in the following wiki.

[https://github.com/heptio/contour](https://github.com/heptio/contour)

3. After creating NGINX or Heptio Contour Controller service, verify that corresponding AWS ELB is created and can reach EC2 instances. This can be verified on AWS Console for the ELB.

4. Create or Modify existing Route53 Hosted Zone record for the domain to point the Ingress Host to the ELB. 
                
		e.g. demo.contrail.poc.net => a9a211f73fbd911e784d512776ed6269-1625321988.us-east-1.elb.amazonaws.com
                
5. Provision the deployment, service, ingress for actual Application.

        1. Host in the ingress must match the record in Route53
        2. Make sure “ingress.kubernetes.io/rewrite-target: /” annotation is present in Ingress Yaml
        3. Specify correct Ingress controller using following annotation in the ingress yaml.

           metadata:
             name: test
             annotations:
             kubernetes.io/ingress.class: “nginx”
             ingress.kubernetes.io/rewrite-target: /