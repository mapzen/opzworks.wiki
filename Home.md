## Who would want to use this?

If you use AWS Opsworks, and want a command line interface that allows you to:

* manage stack json
* manage cookbooks
* generate ssh configurations

## Getting Started Guides

* [Initial Setup](https://raw.githubusercontent.com/wiki/mapzen/opzworks/setup.md)
* [Conventions and Workflow](https://raw.githubusercontent.com/wiki/mapzen/opzworks/workflow.md)
* [A-Z Example](https://raw.githubusercontent.com/wiki/mapzen/opzworks/example.md)
* [SSH Command](https://raw.githubusercontent.com/wiki/mapzen/opzworks/ssh.md)

#### berks

Create an OpsWorks stack: `myapp::dev::us-east`. Note that the naming convention here is important. To use this workflow, you need to adhere to the naming convention of app::env::region. If your app name will have multiple words, use underscores, e.g. my_app.

To go along with this new stack, we need a github repo called `opsworks-myapp`. Create a new branch in the repo called `dev-us-east`. This corresponds directly to the env::region portion of the stack name, so if we add another stack in the future called `myapp::prod::us-west`, we would create a new branch called `prod-us-east`. Clone the repo locally to `<berks-repository-path>/opsworks-myapp`. Create a new Berksfile in the repo with whatever contents you need to run your stack. I'm going to assume a working knowledge of Berkshelf.

Edit the stack settings for `myapp::dev::us-east`. Set `Use Custom Chef Cookbooks` to `Yes`. Set the repository URL to `https://s3.amazonaws.com/<berks-s3-bucket>/myapp-dev-us-east/cookbooks.tgz`. Replace `<berks-s3-bucket>` with the name of the S3 bucket you specified when we got started. Note that you'll need to create the bucket manually: `aws s3 mb s3://<my_bucket>`. You'll want to create an IAM user as well, the credentials for which you can specify in the fields provided. The user only needs `s3:Get` and `s3:List` permissions.

Now we're ready to create a new cookbook repository for our stack. The default opzworks behavior for the `berks` command is to build the berkshelf, bundle it as cookbooks.tgz, and upload it to `<berks-s3-bucket>/project-env-region/cookbooks.tgz`. It will then execute `update_custom_cookbooks` on the stack so that the stack instances retrieve our updated cookbooks.

`opzworks berks myapp` will work in our case if the only stack we have created is myapp. If you have any other stacks that match `myapp`, the code will exit with a message that it detected more than one matching stack, in which case you need to be more explicit: `opzworks berks myapp::dev::us-east`, for example.

If you want to skip the execution of `update_custom_cookbooks` on the remote stack, pass the `--no-update` flag.

#### json

TODO

### SSH Command Overview

Generate and update SSH configuration files, or alternatively return a list of IPs for matching stacks.

Host names are based off the stack naming convention, `project_name::env::region`. The default
is to use public instance IPs (or elastic ip if one is assigned). Passing the `--private` option
will instead use instance private IPs.

For example, if we have a host 'api1' in the stack apiaxle::prod::us-east, the
resultant hostname will be `api1-apiaxle-prod-us-east`

By default, `opsworks ssh` will iterate over all stacks. If you wish to restrict the stacks
it searches, simply pass the stack name (or a partial match) as an argument:

`opzworks ssh myproject::prod`

If you wanted to automatically scrape all your stacks to populate your ssh config, and
you don't want to use the `--update` flag (which will overwrite the entire file contents),
you could do something like:

* add a crontab entry similar to: `0 * * * * /bin/bash -l -c /path/to/opzworks-ssh.sh`
* create `/path/to/opzworks-ssh.sh`:

```bash
# this script reads .ssh/config, drops anything after the matched line,
#   then generates a list of opsworks hosts and appends them to the file.
gsed -i '/OPSWORKS_CRON_LINE_MATCH/q' ~/.ssh/config
opzworks ssh >>~/.ssh/config
```

Note this example assumes the use of a gnu sed-like utility, which on OSX means
installing gnu sed (`brew install gsed` if you're using homebrew). On Linux, simply
change `gsed` to `sed`.

Add the following line to the bottom of your existing ~/.ssh/config:

`# OPSWORKS_CRON_LINE_MATCH`

To return only a list of IPs, pass the `--raw` flag:

`opzworks ssh -r mystack1 mystack2` or `opzworks ssh -r -p mystack`, etc.

