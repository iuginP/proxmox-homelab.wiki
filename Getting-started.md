Before running the project, please check that you have all the [requirements](https://github.com/iuginP/proxmox-homelab/wiki/Requirements).

To build and deploy your infrastructure:

1. **Build VM Templates with Packer**: Create the base images.
2. **Deploy Infrastructure with Terraform**: Provision the VMs using the templates.
3. **Configure VMs with Ansible**: Apply configurations and install necessary software.

# Create VM templates (Packer)

First of all you can create the Ubuntu Server templates compatible with **cloud init**. For example for Ubuntu Server 24.04 LTS you can run the following command:

```
packer build -var-file='environments/test.pkr.hcl' 'builds/ubuntu/24-04-lts/.'
```

In case you need to overwrite an existing VM you can add the option `--force` that will replace it.

# Deploy the infrastructure (Terraform)

You can now create the required VMs using Terraform:

```bash
cd terraform/
terraform init
terraform plan --var-file='../environments/test.tfvars' -out plan
terraform apply plan
```

Once the process completes, you will find all the VMs deployed and ready on your Proxmox hypervisor.

# Configure the infrastructure (Ansible)

Finally you can run your Ansible playbook to configure the servers.

```bash
cd ansible/
make activate
# Check the inventory
export $(grep -v " " "../environments/example/environment.pkr.hcl" | xargs) && ansible-inventory -i ../environments/example/ansible --list
# Deploy the playbook
export $(grep -v " " "../environments/example/environment.pkr.hcl" | xargs) && ansible-playbook -i ../environments/example/ansible playbook.yml
```
