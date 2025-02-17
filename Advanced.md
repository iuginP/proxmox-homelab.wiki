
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

### Ansible: Overview of the docker_app Role

At the core of this Ansible template is the `docker_app` role, which streamlines the process of installing and deploying custom Docker Compose applications. This role provides a flexible and reusable approach for managing containerized applications through Docker Compose. The main components of the role are organized into two key directories:

- **docker_apps**: This directory contains the essential `docker-compose.yml` file along with the main configuration files required for the application. These files define the core structure of the Docker Compose deployment and configuration.
  
- **docker_files**: This folder holds custom configuration files that modify or extend the basic setup defined in `docker_apps`. It includes overrides, additions, and any custom configurations needed for the specific application deployment.

#### Environmental Variables and Custom Paths

One of the strengths of this Ansible template is its ability to be highly flexible through environmental variables. The paths for both the Docker Compose configuration and the custom files are environmentalized, allowing you to deploy applications from different folders or even customize deployment paths.

You can specify different folders for `docker_apps` and `docker_files` as needed for different environments or configurations. Here's an example of how to deploy an application from the default folders:

#### Basic Example: Deploying Traefik

```yaml
# Traefik basic deployment
- name: Provision traefik
  hosts: traefik
  become: true
  tags:
    - traefik
  roles:
    - role: docker_app
      vars:
        docker_app: traefik
```

In this example, the role will deploy the **Traefik** application using the default paths (`docker_apps` and `docker_files`) for the Docker Compose and configuration files.

#### Advanced Example: Deploying Wazuh from Custom Paths

You can also choose to deploy applications from custom paths. For instance, if you'd like to install **Wazuh** from a different directory structure, you can do so by specifying the relative paths for the Docker Compose files and configuration files as follows:

```yaml
# Wazuh deployment from custom paths
- name: Provision wazuh
  hosts: wazuh
  become: true
  tags:
    - wazuh
  roles:
    - role: docker_app
      vars:
        docker_apps_relative_path: "docker_sec_apps"
        docker_files_relative_path: "docker_sec_files"
        docker_app: wazuh
```

In this case, the role will search for the application files in the `docker_sec_apps` and `docker_sec_files` directories, allowing for greater flexibility in your deployment structure.

#### Key Benefits of the `docker_app` Role

- **Modularity**: The ability to use different configuration paths for different applications allows for a more modular deployment approach.
- **Environment-specific configurations**: Custom paths and environmental variables ensure that the deployment can be tailored to various environments and use cases, such as security-focused applications or networking tools.
- **Reusability**: The role can be reused across multiple applications, reducing redundancy and improving maintainability in your Ansible playbooks.

By leveraging the power of this role, you can easily scale your Docker Compose deployments while maintaining clear separation between configuration files and application specifics.