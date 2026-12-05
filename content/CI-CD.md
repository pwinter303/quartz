---
title: CI-CD
tags: []
category: Computer
subcategory: Programming & Databases
publish: true
---
## Installing / Setup

- [Do This](https://support.atlassian.com/bitbucket-cloud/docs/deploy-to-aws-with-codedeploy/) the only issue I had was that DEPLOYMENT_GROUP had to be added as a variable and it doesn't show it as requried
- Clone AWS Sample Repository in Bitbucket..
  - go to [Downloads](https://bitbucket.org/bitbucketpipelines/example-aws-code-deploy/downloads/), copy link
  - in Bitbucket\... CREATE NEW REPOSITORY\... then click IMPORT REPOSITORY\... then paste the download link from step above
  - then in SourceTree or VS CODE, clone repository\... from there you can make changes and push it back to bitbucket

## Commands

- Restarting Code Deploy Agent (on ec2 instance): SSH into box: `sudo service codedeploy-agent restart`
- Check Codedeploy Agent Status: systemctl status codedeploy-agent

## File Locations

- deployment logs: /var/log/aws/codedeploy-agent
