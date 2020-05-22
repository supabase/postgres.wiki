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

### Create the Digital Ocean snapshot

```
$ packer build \
  -var "do_token=$DO_TOKEN" \
  -var "region=$REGION" \
  -var "snapshot_regions=$SNAPSHOT_REGIONS" \
  digitalOcean.json
```

### Notes

To be in line with the standards of images found in the Digital Ocean Marketplace, scripts found in `scripts` are also ran to clean up the snapshot and make it compatible with the Marketplace. They are taken from [here](https://github.com/digitalocean/marketplace-partners/tree/master/scripts). More information on what these scripts achieve can be found [here](https://github.com/digitalocean/marketplace-partners/blob/master/getting-started.md).
