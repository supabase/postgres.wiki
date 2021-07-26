# Quick install

We are still in the process of registering for the AWS Marketplace. Subscribe to the releases on this repo to get notified when we are accepted.

<kbd><img src="https://gitcdn.xyz/repo/supabase/supabase/master/web/static/watch-repo.gif" alt="Watch this repo"/></kbd>

# Build from scratch

### Build

- `AWS_ACCESS_KEY`, `AWS_SECRET_KEY`, `SNAPSHOT_NAME`, `REGION`, and `AMI_REGIONS` all need to be defined. A list of valid AWS regions can be found [here](https://docs.aws.amazon.com/general/latest/gr/ec2-service.html).
```
$ export AWS_ACCESS_KEY=your_aws_access_key
$ export AWS_SECRET_KEY=your_aws_secret_key
$ export SNAPSHOT_NAME=your_snapshot_name
$ export REGION=your_chosen_region
$ export AMI_REGIONS=your_chosen_regions_separated_with_a_comma(,)
```

`ANSIBLE_ARGUMENTS` by default excludes PgBouncer and PostgREST.
```
"--skip-tags,update-only,--skip-tags,install-postgrest,--skip-tags,install-pgbouncer,--skip-tags,install-supabase-internal"
```

If you want to install any of them into your image, set the value for `ANSIBLE_ARGUMENTS` while omitting the following parts:
```
# Remove this part to install PgBouncer
"--skip-tags,install-pgbouncer"

# Remove this part to install PostgREST
"--skip-tags,install-postgrest"
```

###  Create the AWS AMI
```
# Builds x86 image
$ packer build \
  -var "aws_access_key=$AWS_ACCESS_KEY" \
  -var "aws_secret_key=$AWS_SECRET_KEY" \
  -var "name=$SNAPSHOT_NAME" \
  -var "region=$REGION" \
  -var "ami_regions=$AMI_REGIONS" \
  -var "ansible_arguments=$ANSIBLE_ARGUMENTS" \
  amazon.json

# Builds ARM image
$ packer build \
  -var "aws_access_key=$AWS_ACCESS_KEY" \
  -var "aws_secret_key=$AWS_SECRET_KEY" \
  -var "name=$SNAPSHOT_NAME" \
  -var "region=$REGION" \
  -var "ami_regions=$AMI_REGIONS" \
  -var "ansible_arguments=$ANSIBLE_ARGUMENTS" \
  amazon-arm.json
```

Once this is complete, you now have a snapshot or AMI available to use for any of your droplets or EC2 instances respectively.