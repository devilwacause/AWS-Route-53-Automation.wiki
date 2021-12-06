# Installation Steps

## Fresh Install w/o AWS CLI

Install the AWS CLI.

[AWS Instructions For Installing AWS CLI to Linux](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)

Create your IAM user to be used with the application.  (Currently, this does not support the use of profiles).

Run `sudo aws configure` _** <- Important to run as root, so that credentials are saved under root. **_

## Install w/ AWS CLI

Update or create a new IAM user with permissions to manage the Route53 Service.

If user will be the same as normal account AWS CLI user (updating IAM user), you can copy the current ~/.aws folder under the root user and continue.


## Install JQ

Depending on your distribution, your installation may vary.

Ubuntu -> sudo apt-get install jq







