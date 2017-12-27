Bitbucket Pipelines is a way to make automatic deploy or build process each time a new commit is pushed to your repo on bitbucket. To enable them, simply go to your repo, go to "Settings->Pipelines->Settings" and check the "Enable Pipelines" option.

After that you'll need to configure the `bitbucket-pipelines.yml` file (which goes on the root of your repo, once you commit it, it will execute the commands you said). That step differs depending on which action you want your pipeline to execute every commit.

## Deploy to AWS OpsWorks

To do this with pipelines, simply use this simple template for your `bitbucket-pipelines.yml`

    # This was adapted from:
    # http://bit.ly/2fRf1F8
    image: python:3.5.1

    pipelines:
      branches:
        master:
          - step:
              script:
                - echo $BITBUCKET_COMMIT
                - ls -lhart
                - apt-get update
                - git init
                - pip install awscli
                - ./stack/opsworks_deploy.sh

This files tells pipelines which branch use (in this case, master), and describes the steps (in this case, installs the awscli and executes the `stack/opsworks_deploy.sh` file. You can set up different steps for different branches.

Now, put in the file `stack/opsworks_deploy.sh` something like this

`aws --region='us-west-2' opsworks create-deployment --stack-id='REPLACE_WITH_YOUR_STACK_ID' --app-id='REPLACE_WITH_YOUR_APP_ID' --command='{"Name": "deploy"}'`

Here, you tell the awscli to execute the command deploy on the specified app from specified stack. The region depends on where your app is (check it on your OpsWorks Stack settings). Also, remember to place the according stack-id (found in your OpsWorks Stack settings as "OpsWorks ID") and app-id (found in your OpsWorks Stack, on your App settings as "OpsWorks ID").

If you havent set up your OpsWorks Stack, check [this awesome wiki page](https://github.com/simian-lab/simian-lab.github.io/wiki/OpsWorks-Stack-(Wordpress))

Finally, you need to make sure bitbucket has access to AWS OpsWorks, so you need to create a user or use an existing user KEY ID and Secret Key. Go to IAM on your AWS console, and under "Users->Add user" create a new one (choose "Programmatic access", as we only need an access key ID and secret access key). To this user, attach these two policies:

1. AWSOpsWorksFullAccess
2. AmazonEC2FullAccess

Once you've created, it will give you an "Access key ID" and a "Secret access key" (click show to see it and copy it somewhere, we'll need it. Now go to your bitbucket repo settings, and under "Pipelines->Environment variables", create two new variables: 

1. AWS_ACCESS_KEY_ID: Place the "Access key ID" from the user you've created.
2. AWS_SECRET_ACCESS_KEY: Place the "Secret access key" text you copied, and mak the variable as "Secured" to encrypt it.

Thats it! Your next commit should be able to deploy to OpsWorks
