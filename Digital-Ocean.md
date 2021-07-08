# Table of Contents
- [Quick install](https://github.com/supabase/postgres/wiki/Digital-Ocean#quick-install)
- [Build from scratch](https://github.com/supabase/postgres/wiki/Digital-Ocean#build-on-top-of-an-existing-version)
- [Build on top of an existing version](https://github.com/supabase/postgres/wiki/Digital-Ocean#build-on-top-of-an-existing-version)
- [Attaching and using a volume](https://github.com/supabase/postgres/wiki/Digital-Ocean#attaching-and-using-a-volume)

# Quick install
### 1. Create your droplet
Head over to our Digital Ocean marketplace [listing](https://marketplace.digitalocean.com/apps/supabase-postgres) and create your droplet. You are free to create one even at the most basic configuration. No restrictions for you here.

### 2. Set up the password for the DB Superuser **postgres**
SSH into your instance using the user **root** and type in the following once you are in:
```
$ sudo -u postgres psql
```

This logs you into the **psql** terminal as the DB Superuser **postgres**.

![psql Screenshot](https://dev-to-uploads.s3.amazonaws.com/i/j0kdzn07wu8uawmr6nmz.png)

Set your password with this command:
```
$ \password
```

Enter your desired password afterward and re-enter it when prompted. Once done, you can now exit your SSH connection.

### 3. Try out your new database
With any SQL client of your choice (Such as [DBeaver](https://dbeaver.io/)), connect to your database with the following credentials:
- Host: **_insert droplet ip address_**
- Port: **5432**
- User: **postgres**
- Password: **_insert your chosen password_**
- Database: **postgres**

# Build from scratch

### Build

- `DO_TOKEN`, `REGION`, `SNAPSHOT_REGIONS` all need to be defined. A list of valid Digital Ocean regions can be found [here](https://www.digitalocean.com/docs/platform/availability-matrix/). For `SNAPSHOT_REGIONS`, regions are all contained in a single string, separated with a comma (eg. **'fra1,nyc1,sgp1'**).
```
$ export DO_TOKEN=your_digital_ocean_token
$ export REGION=your_chosen_region
$ export SNAPSHOT_REGIONS=your_chosen_snapshot_regions
```

- Set the value for `ANSIBLE_ARGUMENTS` to the following so as not to build Supabase internal toolings.
```
$ export ANSIBLE_ARGUMENTS="--skip-tags,update-only,-v,-e,supabase_internal='false'"
```

- If you want to omit building PgBouncer or PostgREST, define `ANSIBLE_ARGUMENTS` accordingly:
```
# Omit PgBouncer
# "--skip-tags,install-pgbouncer" omits it
$ export ANSIBLE_ARGUMENTS="--skip-tags,update-only,--skip-tags,install-pgbouncer,-v,-e,supabase_internal='false'"

# Omit PostgREST
# "--skip-tags,install-postgrest" omits it
$ export ANSIBLE_ARGUMENTS="--skip-tags,update-only,--skip-tags,install-pgbouncer,-v,-e,supabase_internal='false'"
```

### Create the Digital Ocean snapshot

```
$ packer build \
  -var "do_token=$DO_TOKEN" \
  -var "region=$REGION" \
  -var "snapshot_regions=$SNAPSHOT_REGIONS" \
  -var "ansible_arguments=$ANSIBLE_ARGUMENTS" \
  digitalOcean.json
```

### Notes

To be in line with the standards of images found in the Digital Ocean Marketplace, scripts found in `scripts` are also ran to clean up the snapshot and make it compatible with the Marketplace. They are taken from [here](https://github.com/digitalocean/marketplace-partners/tree/master/scripts). More information on what these scripts achieve can be found [here](https://github.com/digitalocean/marketplace-partners/blob/master/getting-started.md).

# Build on top of an existing version
If you wish to build on top on an already existing version of Supabase Postgres, you need not build everything from scratch. You can circumvent the long build time. This utilises the [tag feature](https://docs.ansible.com/ansible/latest/user_guide/playbooks_tags.html) of Ansible.

### Making your changes
In the directory `ansible`, you can add new tasks in `playbook.yml`. You would then need to provide each of these new tasks with a tag for it to be identified. For this guide, we will use a tag named `update`.

### Build

- `DO_TOKEN`, `REGION`, `SNAPSHOT_REGIONS`, `IMAGE_NAME` and `ARGS` all need to be defined. A list of valid Digital Ocean regions can be found [here](https://www.digitalocean.com/docs/platform/availability-matrix/). For `SNAPSHOT_REGIONS`, regions are all contained in a single string, separated with a comma (eg. **'fra1,nyc1,sgp1'**). FOR `IMAGE_NAME`, the image name (**supabase-supabasepostgres-18-04**) of the marketplace version of Supabase Postgres should be used.
```
$ export DO_TOKEN=your_digital_ocean_token
$ export REGION=your_chosen_region
$ export SNAPSHOT_REGIONS=your_chosen_snapshot_regions
$ export IMAGE_NAME="supabase-supabasepostgres-18-04"
$ export ARGS="--tags,update"
```
Because we ultimately set the additional argument of `--tags "update"`, we are signaling to Ansible to only run the tasks that have the tag `update`. Everything that has already been built before are skipped. You would need to make sure however that both versions in this repository and the marketplace image of Supabase Postgres are the same. You might be skipping crucial updates otherwise.

### Create the Digital Ocean snapshot

```
$ packer build \
  -var "do_token=$DO_TOKEN" \
  -var "region=$REGION" \
  -var "snapshot_regions=$SNAPSHOT_REGIONS" \
  -var "image_name=$IMAGE_NAME" \
  -var "ansible_arguments=$ARGS" \
  digitalOcean.json
```
# Attaching and using a volume
If you have a volume attached to your droplet, you can make the volume the default data directory for your Postgres server. Instructions provided are with reference to this [guide](https://www.digitalocean.com/community/tutorials/how-to-move-a-postgresql-data-directory-to-a-new-location-on-ubuntu-16-04).

### 1. Determine path for current data directory
```
$ sudo -u postgres psql

postgres=# SHOW data_directory;
```
For the current build of Supabase Postgres, this would return a path of `/var/lib/postgresql/12/main`.

### 2. Determine path for attached volume
```
$ ls /mnt/
```
An example path that we would use for this guide will be `/mnt/volume_sgp1_01`.

### 3. Shut down Postgres
```
$ sudo systemctl stop postgresql
```

### 4. Copy over the data directory over to the attached volume
```
$ sudo rsync -av /var/lib/postgresql /mnt/volume_sgp1_01
```

### 5. Backing up current data directory
```
$ sudo mv /var/lib/postgresql/12/main /var/lib/postgresql/12/main.bak
```

### 6. Point to the new data directory path
```
$ sudo vim /etc/postgresql/12/main/postgresql.conf
```
Inside the configuration, change the following:
```
...
data_directory = `/var/lib/postgresql/12/main`
...
```
to
```
...
data_directory = `/mnt/volume_sgp1_01/postgresql/12/main`
...
```

### 7. Restart Postgres
```
$ sudo systemctl start postgresql
```

### 8. Check if everything is working
- **Check if Postgres is up**
```
$ sudo systemctl status postgresql
```

- **Check if the data directory path has been updated**
```
$ sudo -u postgres psql
```
```
postgres=# SHOW data_directory;
```
At this point, this should return a path of `/mnt/volume_sgp1_01/postgresql/12/main`.

- **Verify the integrity of any existing data**

### 9. Delete back up
```
$ sudo rm -rf /var/lib/postgresql/12/main.bak
```

---
