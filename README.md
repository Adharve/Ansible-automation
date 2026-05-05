# Complete Ansible Automation Project

This document provides the complete structure, code, and execution steps for your Ansible automation project on Red Hat Enterprise Linux.

## 1. Directory Structure

```text
ansible/
├── ansible.cfg
├── site.yml
├── README.md
├── collections/
│   └── requirements.yml
├── group_vars/
│   ├── all.yml
│   ├── dbservers.yml
│   └── vault.yml
├── inventory/
│   └── hosts.ini
└── roles/
    ├── common/
    │   └── tasks/
    │       └── main.yml
    ├── db/
    │   ├── handlers/
    │   │   └── main.yml
    │   └── tasks/
    │       └── main.yml
    └── web/
        ├── handlers/
        │   └── main.yml
        ├── tasks/
        │   └── main.yml
        └── templates/
            └── index.html.j2
```

## 2. Configuration and Inventory

### `ansible.cfg`
```ini
[defaults]
inventory = ./inventory/hosts.ini
roles_path = ./roles
collections_path = ./collections
host_key_checking = False
retry_files_enabled = False

[privilege_escalation]
become = True
become_method = sudo
become_user = root
become_ask_pass = False
```

### `inventory/hosts.ini`
```ini
[webservers]
localhost ansible_connection=local

[dbservers]
localhost ansible_connection=local
```

### `collections/requirements.yml`
```yaml
---
collections:
  - name: ansible.posix
  - name: community.general
  - name: community.mysql
```

## 3. Variables

### `group_vars/all.yml`
```yaml
---
# Variables applicable to all hosts
admin_user: "ansible_admin"
admin_user_groups: "wheel"
web_server_port: 80
db_port: 3306
```

### `group_vars/dbservers.yml`
```yaml
---
db_name: "app_database"
db_user: "app_user"
# The password for this user is stored in vault.yml
```

### `group_vars/vault.yml`
```yaml
---
# This file should be encrypted using: ansible-vault encrypt group_vars/vault.yml
# Command to run playbook: ansible-playbook site.yml --ask-vault-pass
vault_db_password: "SuperSecretPassword123!"
```

## 4. Main Playbook

### `site.yml`
```yaml
---
- name: Configure Common Base System
  hosts: all
  become: yes
  roles:
    - common
  tags: [common]

- name: Deploy Web Servers
  hosts: webservers
  become: yes
  roles:
    - web
  tags: [web]

- name: Deploy Database Servers
  hosts: dbservers
  become: yes
  roles:
    - db
  tags: [db]
```

## 5. Roles

### Common Role
#### `roles/common/tasks/main.yml`
```yaml
---
- name: Ensure admin user is created
  user:
    name: "{{ admin_user }}"
    groups: "{{ admin_user_groups }}"
    append: yes
    state: present
    create_home: yes
  tags: [common, users]

- name: Install common utility packages
  dnf:
    name:
      - vim
      - curl
      - git
      - wget
    state: present
  tags: [common, packages]
```

### Web Role
#### `roles/web/tasks/main.yml`
```yaml
---
- name: Install Apache web server (httpd)
  dnf:
    name: httpd
    state: present
  tags: [web, packages]

- name: Start and enable httpd service
  service:
    name: httpd
    state: started
    enabled: yes
  tags: [web, services]

- name: Configure firewalld to allow HTTP traffic
  ansible.posix.firewalld:
    service: http
    permanent: yes
    state: enabled
    immediate: yes
  tags: [web, firewall]

- name: Deploy dynamic web page from template
  template:
    src: index.html.j2
    dest: /var/www/html/index.html
    owner: apache
    group: apache
    mode: '0644'
  notify: restart httpd
  tags: [web, template]
```

#### `roles/web/handlers/main.yml`
```yaml
---
- name: restart httpd
  service:
    name: httpd
    state: restarted
```

#### `roles/web/templates/index.html.j2`
```html
<!DOCTYPE html>
<html>
<head>
    <title>Ansible Deployed Web Server</title>
    <style>
        body { font-family: sans-serif; margin: 40px; background-color: #f4f4f9; color: #333; }
        h1 { color: #2c3e50; }
        .container { background: #fff; padding: 20px; border-radius: 8px; box-shadow: 0 4px 6px rgba(0,0,0,0.1); }
    </style>
</head>
<body>
    <div class="container">
        <h1>Welcome to the Automated Web Server</h1>
        <p>This page was dynamically generated using Jinja2 templates via Ansible.</p>
        <ul>
            <li><strong>Server hostname:</strong> {{ ansible_hostname }}</li>
            <li><strong>Operating System:</strong> {{ ansible_distribution }} {{ ansible_distribution_version }}</li>
            <li><strong>Configured Web Port:</strong> {{ web_server_port }}</li>
        </ul>
    </div>
</body>
</html>
```

### Database Role
#### `roles/db/tasks/main.yml`
```yaml
---
- name: Install MariaDB server and MySQL python module
  dnf:
    name: 
      - mariadb-server
      - python3-PyMySQL
    state: present
  tags: [db, packages]

- name: Start and enable MariaDB service
  service:
    name: mariadb
    state: started
    enabled: yes
  tags: [db, services]

- name: Configure firewalld to allow MySQL/MariaDB traffic
  ansible.posix.firewalld:
    port: "{{ db_port }}/tcp"
    permanent: yes
    state: enabled
    immediate: yes
  tags: [db, firewall]

- name: Create database
  community.mysql.mysql_db:
    name: "{{ db_name }}"
    state: present
    login_unix_socket: /var/lib/mysql/mysql.sock
  tags: [db, config]

- name: Create database user and grant permissions
  community.mysql.mysql_user:
    name: "{{ db_user }}"
    password: "{{ vault_db_password }}"
    priv: "{{ db_name }}.*:ALL"
    state: present
    host: "%"
    login_unix_socket: /var/lib/mysql/mysql.sock
  tags: [db, config]
```

#### `roles/db/handlers/main.yml`
```yaml
---
- name: restart mariadb
  service:
    name: mariadb
    state: restarted
```

## 6. Commands to Execute Playbook

1. **Install required collections:**
   ```bash
   ansible-galaxy collection install -r collections/requirements.yml
   ```

2. **Encrypt the vault file (if not already done):**
   ```bash
   ansible-vault encrypt group_vars/vault.yml
   ```
   *You will be prompted to create a password.*

3. **Run the playbook:**
   ```bash
   ansible-playbook site.yml --ask-vault-pass
   ```

4. **Run a specific part of the playbook using tags (e.g., only web tasks):**
   ```bash
   ansible-playbook site.yml --ask-vault-pass --tags "web"
   ```

## 7. Verification Steps

1. **Verify Web Server:**
   - Open a browser and navigate to `http://localhost/` (or the IP of the RHEL VM).
   - You should see the custom "Automated Web Server" page with dynamic host data.

2. **Verify Database:**
   - Connect to the database using the new user to ensure access is granted:
     ```bash
     mysql -u app_user -p -e "SHOW DATABASES;"
     ```
   - Enter the vault password (`SuperSecretPassword123!`) when prompted.

3. **Verify User Management:**
   - Check if the admin user exists:
     ```bash
     id ansible_admin
     ```
   - It should return the `uid`, `gid`, and groups including `wheel`.

4. **Verify Firewall:**
   - Check the currently allowed ports/services:
     ```bash
     sudo firewall-cmd --list-all
     ```
   - Ensure `http` and `3306/tcp` are active.
