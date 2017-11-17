# Welcome to the aws-session-tool wiki!

# Why?

We developed this for what we believe to be an easy way of controlling access to AWS CLI and Console in a way consistent with AWS's own recommended best practise of assuming roles using multi-factor authentication. We have split the process into 2 steps, get_session and assume_role. This was done in order to achieve compatibility with Terraform's support for assume-role.

# What?

You need a computer running Bash, we test on Ubuntu, CentOS and OSX. You also need to have your credentials in IAM and permission there to assume the role. Plus you should have an S3 bucket where you maintain the list of roles twhich can be assumed. .... And last, but not least, you need permission to assume the role in the target account!

# How? 

1. Create IAM users, groups and policies - you need a policy in the account with the IAM users that allow the users/groups to assume the role and a policy in the target account establishing the trust, and the role and it's permissions.
