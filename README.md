# shaerpour.nexus

Manage Sonatype Nexus Repository 3 repositories, blob stores, users, and roles with Ansible. The modules call the Nexus REST API from the host that executes the task. Use `localhost` to run a playbook from your controller.

## Install

The collection requires ansible-core 2.19.0 or later and a running Nexus instance. The Nexus account needs permission to read and manage the resources in your playbook.

```bash
ansible-galaxy collection install shaerpour.nexus
```

## Create a hosted raw repository

Save this playbook as `nexus.yml`. Supply your server's base URL and username on the command line. The playbook prompts for the password with input hidden. The action group applies the connection settings to every collection module in the play.

```yaml
---
- name: Manage Nexus repositories
  hosts: localhost
  connection: local
  gather_facts: false
  vars_prompt:
    - name: nexus_password
      prompt: Nexus password
      private: true
  module_defaults:
    group/shaerpour.nexus.all:
      url: "{{ nexus_url }}"
      username: "{{ nexus_username }}"
      password: "{{ nexus_password }}"
  tasks:
    - name: Ensure the releases repository exists
      shaerpour.nexus.repository_raw:
        name: releases-raw
        type: hosted
        state: present
```

Preview the change against your server, then apply it. With the same settings, subsequent runs should report `changed=0`.

```bash
ansible-playbook nexus.yml -e nexus_url=https://nexus.example.com -e nexus_username=automation --check
ansible-playbook nexus.yml -e nexus_url=https://nexus.example.com -e nexus_username=automation
```

## Find a module

| Resource | Modules |
| --- | --- |
| Repositories | `repository_<format>` for Alpine, APT, Composer, Docker, Go, Helm, Maven, npm, NuGet, OCI, PyPI, raw, Terraform, and Yum |
| Storage | `blob_store_file`, `blob_store_s3` |
| Access | `user`, `role` |

Each repository module documents the repository types its format supports. List the installed modules or look up a module's options and examples with these commands.

```bash
ansible-doc -l shaerpour.nexus
ansible-doc shaerpour.nexus.repository_raw
```

## Project resources

- Read the [release notes](CHANGELOG.rst).
- Report bugs or request features in the [issue tracker](https://github.com/shaerpour/shaerpour.nexus/issues).
- Set up a checkout, run tests, and submit changes with the [contributor guide](CONTRIBUTING.md).
- This collection uses the [GNU General Public License v3.0 or later](COPYING).
