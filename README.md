# Ansible role for Roon Server (native install)

This role installs Roon Server natively into an Ubuntu system.

## Requirements

Provisioning host:

- ansible 2.16 or later

Host that will run docker:

- Ubuntu 22.04 or later

## How to use this role

### Method 1: Install using ansible-galaxy

The most robust way to install this role is to use ansible-galaxy,
which is installed with ansible by default. ansible-galaxy is effectively a package manager for ansible. It installs roles
from the community, or from private git repos, into your local machine for use in your playbooks.

Start by adding this role to an ansible-galaxy dependency file. Typically this file lives alongside your playbook file and by convention is named `requirements.yml`.

Add the following section to `requirements.yml`:

```yaml
roles:
  - name: elgeeko1-roon-server-native-ansible
    src: https://github.com/elgeeko1/elgeeko1-roon-server-native-ansible
    version: main
```

If there is already a `roles` section, simply append this role to
add it as a dependency.

Then, install the role using ansible-galaxy:

`ansible-galaxy install -r requirements.yml -v`

### Method 2: Clone this repository into a `roles` directory

Use this method if you plan to modify this role, or if for some
reason the ansible-galaxy method fails.

Starting from your playbook directory, change into the `roles`
directory and clone:

```bash
cd roles/
git clone https://github.com/elgeeko1/elgeeko1-roon-server-native-ansible
```

## Configuring

- `roon_service_user` is the username that will run the Roon Server service. It defaults to `root` which is Roon's recommendation.

## Resources

- Ansible script to deploy Roon Server in a Docker image: [elgeeko1/elgeeko1-roon-server-ansible](https://github.com/elgeeko1/elgeeko1-roon-server-ansible)
- [Roon Labs Linux Install Instructions](https://help.roonlabs.com/portal/en/kb/articles/linux-install)
