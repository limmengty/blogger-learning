# 3. Ansible Configuration Management

## Overview

Ansible is an agentless configuration management and automation tool. It connects to servers over SSH and executes idempotent tasks described in YAML playbooks. Unlike Terraform (which manages infrastructure), Ansible manages the software running on that infrastructure — packages, services, config files, and deployment artifacts.

**Why Ansible:**
- Agentless — no software to install on managed servers
- Idempotent — safe to run multiple times; produces same result
- YAML-based — human-readable playbooks
- Rich module library — 3000+ modules for cloud, containers, networking
- Push or pull — can push commands or run as an agent (AWX)

---

## Core Concepts

### Fundamental Objects

| Object | Description |
|--------|-------------|
| **Inventory** | List of hosts and their connection details (IP, SSH key, port) |
| **Playbook** | A YAML file containing plays that map hosts to tasks |
| **Play** | A set of tasks to run on a specific group of hosts |
| **Task** | A single unit of work (install package, copy file, start service) |
| **Module** | The executable code that performs a task (apt, yum, docker, etc.) |
| **Handler** | A task that runs only when explicitly notified (e.g., restart nginx) |
| **Role** | A reusable collection of tasks, handlers, variables, and templates |
| **Fact** | Collected information about a host (OS version, IP address, etc.) |

### Ansible vs. Terraform

| Aspect | Ansible | Terraform |
|--------|---------|-----------|
| **Manages** | Application layer (OS, packages, configs) | Infrastructure layer (VMs, networks, DNS) |
| **Approach** | Procedural (do this, then that) | Declarative (this is the desired state) |
| **State** | Stateless (no persistent state by default) | State file tracks managed resources |
| **Idempotency** | Built-in (tasks define desired state) | Most resources are idempotent |
| **Use case** | Configure servers, deploy apps | Provision cloud resources |

Use both: Terraform to create infrastructure, Ansible to configure it.

---

## Inventory Management

### Static Inventory (INI Format)

hosts.ini:

```ini
[app_servers]
192.168.1.10 ansible_user=ubuntu ansible_ssh_private_key_file=~/.ssh/prod_key
192.168.1.11 ansible_user=ubuntu ansible_ssh_private_key_file=~/.ssh/prod_key
192.168.1.12 ansible_user=ubuntu ansible_ssh_private_key_file=~/.ssh/prod_key

[db_servers]
192.168.1.20 ansible_user=ubuntu ansible_ssh_private_key_file=~/.ssh/prod_key

[load_balancers]
192.168.1.30 ansible_user=ubuntu ansible_ssh_private_key_file=~/.ssh/prod_key
```

### Static Inventory (YAML Format)

hosts.yaml:

```yaml
all:
  children:
    app_servers:
      hosts:
        192.168.1.10:
          ansible_user: ubuntu
          ansible_ssh_private_key_file: ~/.ssh/prod_key
        192.168.1.11:
          ansible_user: ubuntu
          ansible_ssh_private_key_file: ~/.ssh/prod_key
    db_servers:
      hosts:
        192.168.1.20:
          ansible_user: ubuntu
```

### Dynamic Inventory

For cloud environments, use dynamic inventory plugins:

```bash
# AWS EC2 dynamic inventory
ansible-inventory -i aws_ec2.yaml --list

# GCP dynamic inventory
ansible-inventory -i gcp_compute.yaml --list
```

```yaml
# aws_ec2.yaml
plugin: amazon.aws.aws_ec2
regions:
  - us-east-1
filters:
  tag:Environment: production
  tag:Role: app-server
compose:
  ansible_user: "'ubuntu'"
```

---

## Playbook Structure

### Basic Playbook

```yaml
# base-server.yml
---
- name: Base server configuration
  hosts: app_servers
  become: true  # Run as sudo
  vars:
    ntp_server: time.google.com
    timezone: America/New_York

  tasks:
    - name: Update apt cache
      ansible.builtin.apt:
        update_cache: yes
        cache_valid_time: 3600

    - name: Install common packages
      ansible.builtin.apt:
        name:
          - curl
          - wget
          - git
          - vim
          - htop
          - unzip
        state: present

    - name: Set timezone
      community.general.timezone:
        name: "{{ timezone }}"

    - name: Configure NTP
      ansible.builtin.template:
        src: ntp.conf.j2
        dest: /etc/ntp.conf
        mode: '0644'
      notify: Restart NTP

  handlers:
    - name: Restart NTP
      ansible.builtin.service:
        name: ntpd
        state: restarted
```

### Tags for Selective Execution

```yaml
tasks:
  - name: Install Docker
    ansible.builtin.apt:
      name: docker-ce
    tags: ['docker']

  - name: Configure firewall
    ansible.builtin.ufw:
      rules:
        - { rule: 'limit', port: 22, proto: tcp' }
    tags: ['firewall']
```

Run only tagged tasks:
```bash
ansible-playbook server.yml --tags docker,firewall
```

---

## Roles

Roles are the primary way to package and reuse Ansible content. A role has a standardized directory structure:

```
roles/
└── common/
    ├── tasks/
    │   └── main.yml
    ├── handlers/
    │   └── main.yml
    ├── templates/
    │   └── ntp.conf.j2
    ├── vars/
    │   └── main.yml
    ├── defaults/
    │   └── main.yml
    └── meta/
        └── main.yml
```

### Creating a Role

```bash
ansible-galaxy init roles/docker --offline
```

### Using Roles in a Playbook

```yaml
# deploy.yml
---
- name: Deploy application servers
  hosts: app_servers
  become: true

  roles:
    - role: common  # Base server setup
    - role: docker  # Install Docker
    - role: app-server  # Deploy the application
```

---

## Deployment Playbook Example

### Microservice Deployment Role

```yaml
# roles/app-server/tasks/main.yml
---
- name: Create deploy directory
  ansible.builtin.file:
    path: "{{ deploy_directory }}"
    state: directory
    owner: "{{ app_user }}"
    group: "{{ app_user }}"
    mode: '0755'

- name: Copy Docker image archive
  ansible.builtin.copy:
    src: "{{ image_tarball }}"
    dest: "{{ deploy_directory }}/image.tar"
    owner: "{{ app_user }}"
    group: "{{ app_user }}"
    mode: '0640'
  when: image_tarball is defined

- name: Load Docker image
  community.docker.docker_image:
    name: "{{ app_name }}"
    tag: "{{ app_version }}"
    source: load
    load_path: "{{ deploy_directory }}/image.tar"
  when: image_tarball is defined

- name: Stop existing container
  community.docker.docker_container:
    name: "{{ app_name }}"
    state: stopped
  ignore_errors: yes

- name: Launch container
  community.docker.docker_container:
    name: "{{ app_name }}"
    image: "{{ app_name }}:{{ app_version }}"
    state: started
    restart_policy: always
    ports:
      - "{{ app_port }}:{{ app_port }}"
    env: "{{ app_env }}"
    volumes:
      - "{{ deploy_directory }}/config:/config:ro"
    user: "{{ app_user }}"
  notify: Restart app if changed

- name: Wait for application health check
  ansible.builtin.uri:
    url: "http://localhost:{{ app_port }}/actuator/health"
    status_code: 200
  register: health_check
  until: health_check.status == 200
  retries: 30
  delay: 2

- name: Clean up deployment files
  ansible.builtin.file:
    path: "{{ deploy_directory }}/image.tar"
    state: absent
  when: image_tarball is defined
```

### Deploy Playbook with Variables

```yaml
# playbooks/deploy.yml
---
- name: Deploy auth-service
  hosts: app_servers
  become: true

  vars:
    app_name: auth-service
    app_version: "{{ lookup('env', 'DEPLOY_VERSION') }}"
    app_port: 8080
    deploy_directory: /opt/services/auth-service
    app_user: app
    app_env:
      SPRING_PROFILES_ACTIVE: production
      DB_HOST: postgres.internal
      DB_PASSWORD: "{{ vault_db_password }}"

  tasks:
    - include_role:
        name: app-server

  handlers:
    - name: Restart app if changed
      community.docker.docker_container:
        name: "{{ app_name }}"
        state: stopped
      notify: Start app

    - name: Start app
      community.docker.docker_container:
        name: "{{ app_name }}"
        state: started
```

### Running the Playbook

```bash
# Run with specific inventory
ansible-playbook playbooks/deploy.yml -i inventory/production/hosts.yml

# Pass vault password
ansible-playbook playbooks/deploy.yml -i inventory/production/hosts.yml --vault-id vault.pass

# Run with specific version
DEPLOY_VERSION=v1.2.3 ansible-playbook playbooks/deploy.yml -i inventory/production/hosts.yml

# Limit to specific host
ansible-playbook playbooks/deploy.yml -i inventory/production/hosts.yml --limit 192.168.1.10
```

---

## Vault: Managing Secrets

Ansible Vault encrypts sensitive files so they can be stored in Git.

### Creating an Encrypted File

```bash
# Create a new encrypted file
ansible-vault create vault.yml

# Edit an existing encrypted file
ansible-vault edit vault.yml

# Encrypt a plain text file
ansible-vault encrypt_string "my_secret_password" --name "vault_db_password"
```

### Inline Vault Encryption

```yaml
# vars/vault.yml (encrypted with Ansible Vault)
$ANSIBLE_VAULT;1.1;AES256
616263...  # Encrypted content
```

```yaml
# playbook.yml
---
- name: Deploy app
  hosts: app_servers
  vars_files:
    - vault.yml  # Decrypted at runtime using vault password
  tasks:
    - community.docker.docker_container:
        name: app
        env:
          DB_PASSWORD: "{{ vault_db_password }}"
```

### Running Playbooks with Vault

```bash
# Interactive vault password prompt
ansible-playbook deploy.yml --ask-vault-pass

# Use a password file
ansible-playbook deploy.yml --vault-id vault.pass

# Use different passwords for different environments
ansible-playbook deploy.yml --vault-id prod@vault-prod.pass --vault-id dev@vault-dev.pass
```

---

## Idempotency Best Practices

Ansible tasks are idempotent by design. Writing idempotent tasks means they can be safely re-run without side effects.

### Do: Use State Parameters

```yaml
# Correct — idempotent
- name: Install nginx
  ansible.builtin.apt:
    name: nginx
    state: present  # Only installs if not present

# Correct — idempotent
- name: Create directory
  ansible.builtin.file:
    path: /opt/app
    state: directory  # Creates if missing, does nothing if exists

# Incorrect — not idempotent
- name: Run setup script
  ansible.builtin.shell: ./setup.sh  # Runs every time
```

### Do: Use Handlers for Side Effects

```yaml
handlers:
  - name: Restart nginx
    ansible.builtin.service:
      name: nginx
      state: restarted

tasks:
  - name: Copy nginx config
    ansible.builtin.template:
      src: nginx.conf.j2
      dest: /etc/nginx/nginx.conf
    notify: Restart nginx  # Only runs if config changed
```

### Do: Check for Changes Before Acting

```yaml
- name: Update application config
  ansible.builtin.copy:
    src: app.conf
    dest: /opt/app/config.conf
    mode: '0644'
  register: config_update

- name: Restart app only if config changed
  ansible.builtin.service:
    name: app
    state: restarted
  when: config_update.changed
```

---

## Common Patterns

### Pattern 1: Rolling Deployment Across Hosts

Deploy to one host at a time to maintain availability:

```yaml
- name: Rolling deploy
  hosts: app_servers
  serial: 1  # Deploy to one server at a time

  tasks:
    - name: Stop health check
      ansible.builtin.uri:
        url: "http://localhost:{{ health_check_port }}/health"
        status_code: 503

    - name: Deploy new version
      include_role:
        name: app-server

    - name: Wait for healthy
      ansible.builtin.uri:
        url: "http://localhost:{{ health_check_port }}/health"
        status_code: 200
```

### Pattern 2: Health Check Before Proceeding

```yaml
- name: Verify database is reachable
  ansible.builtin.wait_for:
    host: "{{ db_host }}"
    port: 5432
    delay: 5
    timeout: 30
```

### Pattern 3: Conditional Execution Based on OS

```yaml
- name: Install appropriate package manager
  ansible.builtin.package:
    name: docker-ce
  when: ansible_os_family == "Debian"

- name: Install Docker
  ansible.builtin.package:
    name: docker
  when: ansible_os_family == "RedHat"
```

---

## Integration with CI/CD

### Jenkins Using Ansible

```groovy
// Jenkinsfile
pipeline {
  agent { label 'ansible-node' }

  stages {
    stage('Build') {
      steps {
        sh './mvnw package -DskipTests'
      }
    }

    stage('Ansible Deploy') {
      steps {
        ansiblePlaybook vaultCredentialsId: 'ansible-vault',
          inventory: 'inventory/production/hosts.yml',
          playbook: 'playbooks/deploy.yml',
          extras: "-e app_version=${env.GIT_COMMIT}"
      }
    }
  }
}
```

---

## Next Steps

- **[→ Terraform](../iac/)** — to learn infrastructure provisioning before server configuration
- **[→ Kubernetes](../kubernetes/)** — to learn container orchestration for production deployments
- **[→ Security](../security/)** — for securing Ansible playbooks and managing encrypted secrets
