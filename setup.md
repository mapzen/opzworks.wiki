### Initial Setup

You should have a recent ruby version (2.x) installed.

Install [ChefDK](https://downloads.chef.io/chef-dk/)

`gem install opzworks`

edit your `~/.aws/config` and add a section similar to the following:

```
[opzworks]
ssh-user-name         = grant
berks-github-org      = mapzen
berks-s3-bucket       = mapzen.opsworks
berks-repository-path = /Users/grant/repos/mapzen/projects-opsworks
```

`ssh-user-name` is your opsworks user name

`berks-github-org` is the Github org under which you'll have all the repos we'll be working with to manage your OpsWorks stacks

`berks-s3-bucket` is the S3 directory to which we'll push all cookbooks

`berks-repository-path` is the local directory under which we'll place all the repositories used to manage your stacks
