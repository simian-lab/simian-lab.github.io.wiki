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

This files tells pipelines which branch use (in this case, master), and describes the steps (in this case, installs the awscli and executes the `stack/opsworks_deploy.sh` file. You can set up different steps for different branches
