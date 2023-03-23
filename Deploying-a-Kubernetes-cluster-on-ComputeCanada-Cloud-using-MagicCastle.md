# Introduction
The ORCESTRA Data Processing Layer executes Snakemake pipelines on a Kubernetes cluster. Currently the API uses a Kubernetes cluster deployed on ComputeCanada Cloud (CCC). Based on the recommendations from ComputeCanada, the cluster is deployed using their Terraform-based tool called [MagicCastle](https://github.com/ComputeCanada/magic_castle/tree/main/docs#4-configuration). 
This page outlines instructions on how to deploy a Kubernetes cluster on CCC using MagicCastle.

While it is unlikely that the Kubernetes cluster needs to be redeployed often, it is a good idea to be familiar with the process for troubleshooting purposes, or improvements can be made to the cluster if necessary.

# Pre-requisite
1. Have access to rpp-bhaibeka project on ComputeCanada Cloud's [Arbutus cloud portal](https://arbutus.cloud.computecanada.ca/).
2. If you do not have a [ComputeCanada account](https://ccdb.computecanada.ca/security/login), create one and work with Benjamin to get access to the prr-bhaibeka project where the API VM and the Kubernetes cluster are deployed.

# Kubernetes Deployment
The files used in the deployment with MagicCastle are all located in [MinoruSandbox](https://github.com/bhklab/MinoruSandbox/blob/master/KubernetesDeployment/README.md) repository.
The directory contains all scripts and files required to deploy Kubernetes with horizontal pod autoscaler.

## Instruction
### Preparation
1. Ensure that you have access to your Compute Canada Cloud project.
2. [Install Terraform](https://learn.hashicorp.com/tutorials/terraform/install-cli).
3. Generate ssh key to be used for the cluster deployment and access.
4. [Add the ssh key to ssh-agent](https://www.ssh.com/academy/ssh/agent) so that Terraform can use the authentication agent to access the cluster.

### 1. Download OpenStack Open RC File
1. Download your OpenStack Open RC file. It is project-specific and contains the credentials used by Terraform to communicate with OpenStack API. To download, using OpenStack web page go to: Project → API Access, then click on Download OpenStack RC File then right-click on OpenStack RC File (Identity API v3), Save Link as..., and save the file.
2. In a terminal located in the same folder as your OpenStack RC file, source the OpenStack RC file: `source *-openrc.sh`

### 2. Magic Castle
1. Download [the latest release](https://github.com/ComputeCanada/magic_castle/releases) of MagicCastle for OpenStack
2. Unpack the release.
3. Replace the `main.tf` file with the `main.tf` found in this directory. The `main.tf` in this directory is based on [the Kubernetes deplyoment example](https://github.com/ComputeCanada/magic_castle/blob/main/examples/advanced/k8s/openstack/main.tf). Modify the instances, volumes and other parameters if necessary.
4. In a terminal, change your current directory to the directory containing `main.tf`.
5. Initiate the Terraform state : `terraform init`.
6. Verify the Terraform plan : `terraform plan`.
7. Apply the Terraform plan : `terraform apply`. This will deploy a Kubernetes cluster in the cloud project.
8. Once the deployment is complete, the terminal will display an external IP address of the master node.
9. Go to ComputeCanada Arbutus cloud dashboard, verify that all the instances have been created.
10. Click on the master node instance, and ensure that under the Security Groups, `ALLOW IPv4 6443/tcp from 0.0.0.0/0` is present.
11. If not, go to Network > Security Groups from the right hand menu, find the security group used for the cluster, and click on 'Manage Rules`, then click `Add Rule` to add `Custom TCP Rule` with port set to 6443. This is done so that kubectl from the snakemake-kubernetes-api instance can access the cluster.

If you'd like to delete the cluster, use `terraform destroy`.

### 3. Cluster Configuration
Before configuring the cluster: It takes some time for the kubernetes cluster to be ready (15- 20 min). 
When the cluster is ready, you should find /etc/kubernetes directory created in the master node VM.

1. ssh into the master node with the ssh key you used to create the cluster: `ssh -i [location of the ssh key] centos@[external IP]`
Once in the node, 
2. Run the following commands to configure kubectl to use the kubectl command as a regular user. [Reference](https://docs.oracle.com/en/operating-systems/olcne/1.1/orchestration/kubectl-setup-master.html#):
   ```
   mkdir -p $HOME/.kube
   sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
   sudo chown $(id -u):$(id -g) $HOME/.kube/config
   export KUBECONFIG=$HOME/.kube/config
   echo 'export KUBECONFIG=$HOME/.kube/config' >> $HOME/.bashrc
   ```
3. Run `kubectl cluster-info` to test if the kubectl works.

### 4. Horizintal Pod Autoscaling Example
For this example, copy the yaml files in `yaml` directory to the master node `scp -i [ssh key location] -r [local yaml location]/yaml centos@[external IP address]:~/yaml`. Ideally, use config files stored and version controlled in GitHub. 
Verify that the metrics-server is deployed: `kubectl get deploy,svc -n kube-system | egrep metrics-server`
1. Deploy metric-server: `kubectl apply -f [location of the metrics server]/metrics-server.yaml`
2. Deploy an example app and service. Modify the `externalIPs` field in `php-apache` Service configuration in `php-apache.yaml` to the external IP address assigned to the master node. Run: `kubectl apply -f [location of the app and service yaml file]/php-apache.yaml`.
3. Deploy HorizontalPodAutoscaler: `kubectl apply -f [location of the autoscaler config file]/hpa-example.yaml`.
4. `kubectl get hpa` will display currently deployed HPA with CPU and memory usage.
5. When requests are made to the sample app at `http://[external IP]/30001`, the CPU usage will start to increase.
6. Once the load exceeds the upper limit, additional pods will be created.
7. When the load is reduced, the pods are removed to minimum (take 10 to 20 minutes).