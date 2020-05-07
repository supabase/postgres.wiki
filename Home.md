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

## Features
This section describes how to enable each feature in your database or schema.

### readonly role
 - For the `public` schema under the database `postgres`, all roles have been stripped of access aside from the superuser `postgres`.
- A role called `public_readonly` which has readonly access to the `public` schema is made available.
- This is only a role, not a user. Future users can be granted this role to inherit the readonly privilege:
```
CREATE USER sample_user WITH ENCRYPTED PASSWORD 'sample_password';
GRANT public_readonly TO sample_user;
```

### PostGIS
```
-- Install
CREATE EXTENSION postgis;

-- Check if PostGIS is indeed installed
select postgis_full_version();
```

### pgTAP
```
-- Install
CREATE EXTENSION pgtap;

-- Check if pgtap is indeed installed
select pgtap_version();
```

### plv8
```
-- Install
CREATE EXTENSION plv8;

-- Check if plv8 is indeed installed
select plv8_version();
```

### plpython3u
```
-- Install
CREATE EXTENSION plpython3u;

-- Check if plpython3u is indeed installed
-- You should be able to successfully write functions such as:
CREATE FUNCTION pymax (a integer, b integer)
  RETURNS integer
AS $$
  if a > b:
    return a
  return b
$$ LANGUAGE plpythonu;
```

## Customizing 

1. The Postgres server can be further customized. Available provisioning variables that can be manipulated are found in `ansible/vars.yml`
2. There are also additional provisioning variables from the role [anxs.postgres](https://github.com/ANXS/postgresql). The exhaustive list can be found [here](https://github.com/ANXS/postgresql/blob/master/defaults/main.yml).

