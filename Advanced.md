
This section describes how to extend and modify the templates used in the Proxmox Homelab project.

## Packer: Create a New Template

To create a new VM template, define your template configuration in the `builds/` directory.

1. Create a new folder under `builds/` (e.g., `builds/debian/12/`).
2. Add your Packer JSON or HCL configuration file.
3. Run the build command:

```bash
packer build -var-file='environments/test.pkr.hcl' 'builds/debian/12/.'
```

The new template will be created and stored in Proxmox, ready for use.

If you need to create new Ubuntu templates you can reuse the cloudinit and data configuration folders that are already defined, since the configuration is mostly environmentalized. You can always start by duplicating the `ubuntu-server.pkr.hcl` file.

## Terraform: Deploy a New VM

You can deploy a new VM from either a template or an ISO.

- **From a template**: You can find an example in the `vm-test.tf`. It will configure the machine using the cloud-init configuration.

* **From an ISO**: Create a VM from an ISO, such as `vm-opnsense`, which also downloads the ISO directly from a URL.

## Ansible: Customize the Playbook

To customize your infrastructure, modify the Ansible roles and tasks.

- You can customize the main `ansible/playbook.yml` to change the main deployment configuration.
- You can create new custom roles to `ansible/roles/`.
- You can create new custom playbooks in `ansible/playbooks`.
- You can customize the inventory providing more variables and updating the existing ones for each group or host.

You can use the `inventory.proxmox.yml` file to dynamically load the inventory configuration from the Proxmox Hypervisor itself. This file leverages the Proxmox API to fetch a real-time inventory of your virtual machines, allowing you to manage and orchestrate them with Ansible seamlessly. Ensure that your Proxmox credentials and API endpoint are correctly configured in your `environment.tfvars` to make this dynamic inventory work smoothly.