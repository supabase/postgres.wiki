Use the sidebar to find the Postgres image that you prefer.

## Build from scratch

Each page has instructions for how you can build your own Postgres image. Before you begin, make sure you have set up your computer with the following pre-requisites:

#### Install Packer

[See installations steps](https://www.packer.io/intro/getting-started/install.html)

#### Set up Ansible

[Install Ansible](https://docs.ansible.com/ansible/latest/installation_guide/index.html)

Install the Ansible role `ANXS.postgresql`.
```
$ ansible-galaxy install anxs.postgresql -r ansible/install_roles.yml --force
```
 

## Customizing 

1. The Postgres server can be further customized. Available provisioning variables that can be manipulated are found in `ansible/vars.yml`
2. There are also additional provisioning variables from the role [anxs.postgres](https://github.com/ANXS/postgresql). The exhaustive list can be found [here](https://github.com/ANXS/postgresql/blob/master/defaults/main.yml).

