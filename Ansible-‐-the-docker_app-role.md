### Overview of the docker_app Role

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

### Docker Apps Directory Overview

The `docker_apps` directory contains configurations for deploying **Traefik** and other common applications using Docker. The structure is as follows:

```
docker_apps
├── ...
├── nginx
    └── ...
└── traefik
    ├── conf.d
    │   └── traefik_dashboard.yml.j2
    ├── docker-compose.yml.j2
    ├── README.md
    └── traefik.yml.j2
```

#### File Handling

- Files with the `.j2` extension are Jinja2 templates. These files will be rendered using your playbook variables and transferred without the `.j2` extension.
  
- Files without the `.j2` extension (e.g., images, keys, static HTML) are copied as-is, without templating.

#### Example: Traefik Configuration

- **traefik**: Contains templates for configuring Traefik:
  - `traefik_dashboard.yml` (Dashboard template) after substitution
  - `docker-compose.yml` (Docker Compose template) after substitution
  - `traefik.yml` (Main Traefik configuration) after substitution
  - `README.md` (Documentation for setting up Traefik)

You can define custom environment variables with app-specific prefixes to avoid conflicts. For instance:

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
        traefik_image: "traefik:latest"
        traefik_log_level: INFO
        traefik_entrypoints:
          - name: web
            port: 80
            redirect: websecure
          - name: websecure
            port: 443
```
