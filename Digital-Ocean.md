# Quick install

We are still in the process of registering for the Digital Ocean marketplace. Subscribe to the releases on this repo to get notified when we are accepted.

Side note: it's an outrage that nobody has made Postgres easily available on DO yet.

<kbd><img src="https://gitcdn.xyz/repo/supabase/supabase/master/web/static/watch-repo.gif" alt="Watch this repo"/></kbd>


# Build from scratch

**Before you begin**

The following prerequisites must be installed:

*  [Packer](https://www.packer.io/intro/getting-started/install.html)
*  [Ansible](https://docs.ansible.com/ansible/latest/installation_guide/index.html)
 

### Install the Ansible role `ANXS.postgresql`.
```
$ ansible-galaxy install ANXS.postgresql -r tasks/install_roles.yml --force
```

### Build

- `AWS_ACCESS_KEY`, `AWS_SECRET_KEY`, `SNAPSHOT_NAME` and `REGION` all need to be defined. A list of valid AWS regions can be found [here](https://docs.aws.amazon.com/general/latest/gr/ec2-service.html).
```
$ export AWS_ACCESS_KEY=your_aws_access_key
$ export AWS_SECRET_KEY=your_aws_secret_key
$ export SNAPSHOT_NAME=your_snapshot_name
$ export REGION=your_chosen_region
```

###  Create the AWS AMI
```
$ packer build \
  -var "aws_access_key=$AWS_ACCESS_KEY" \
  -var "aws_secret_key=$AWS_SECRET_KEY" \
  -var "name=$SNAPSHOT_NAME" \
  -var "region=$REGION" \
  amazon.json
```

Once this is complete, you now have a snapshot or AMI available to use for any of your droplets or EC2 instances respectively.

