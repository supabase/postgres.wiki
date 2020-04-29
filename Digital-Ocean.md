# Digital Ocean

## Marketplace

We are still in the process of registering for the Digital Ocean marketplace. Subscribe to our releases to get a notification when we are accepted

<small>
Side note: it's an outrage that nobody has made Postgres easily available on DO yet.
</small>

<p align="center">
<kbd><img src="https://gitcdn.xyz/repo/supabase/supabase/master/web/static/watch-repo.gif" alt="Watch this repo"/></kbd>
</p>



## Build from scratch


### Before you begin

*  [Packer](https://www.packer.io/intro/getting-started/install.html)
*  [Ansible](https://docs.ansible.com/ansible/latest/installation_guide/index.html)
 

### Walkthrough

#### Install the Ansible role `ANXS.postgresql`.
```
$ ansible-galaxy install ANXS.postgresql -r tasks/install_roles.yml --force
```

#### Build
- `DO_TOKEN`, `SNAPSHOT_NAME` and `REGION` all need to be defined. A list of valid Digital Ocean regions can be found [here](https://www.digitalocean.com/docs/platform/availability-matrix/).
```
$ export DO_TOKEN=your_digital_ocean_token
$ export SNAPSHOT_NAME=your_snapshot_name
$ export REGION=your_chosen_region
```

- Create the Digital Ocean snapshot
```
$ packer build \
  -var "do_token=$DO_TOKEN" \
  -var "name=$SNAPSHOT_NAME" \
  -var "region=$REGION" \
  digitalOcean.json
```
