Note:
In order to do this you should already have an OpenShift account and you should already have access to Simian's domain. Also you need to have access to Shippable.

This instructions are for existing GitHub or BitBucket projects. New projects have somewhat different considerations.

#Before anything
You should check that there is a gear available for you app. to do this, simply see how many apps does the simian domain have (currently it has a top of 3 gears to use). If all gears are in use, delete an app (CAREFULLY!! Ask Which one is no longer being used) before you create the new one.

# Creating the app
This is simple enough. Just create a new application with a PHP 5.4 cartridge. You need to leave the _Source Code_ field blank, you'll sync the repo in the next step.

Afterwards, add a MySQL 5.5 cartridge and a  phpMyAdmin 4.0 cartridge.

When you add the last two, it will show you the database name, root user and the root password. Store them for later use.

Also, store the `Source Code` URL that appears on the openshift app (should look something like this `ssh://5474b85becb8d41a9800002b@aij-simian.rhcloud.com/~/git/aij.git/`).

#Configure openshift on the proyect code
In your WP Proyect you should add two folders (in case you don't have them yet): stack and .openshift.

- For stack, place `openshift-config.php`, which is a copy of wp-config.php but replace the database name, root user and the root password for the ones given by openshift.
- For .openshift you can copy the one created in, for example,[The monkey blog](https://github.com/simian-lab/blog/tree/develop/.openshift). This one already has the `post_deploy` hook that allows you to copy the `stack/openshift-config.php`.

`cp $OPENSHIFT_REPO_DIR/stack/openshift-config.php $OPENSHIFT_REPO_DIR/wp-config.php`

Make sure the OpenShift stuff (namely the .openshift folder) is in all the important branches (develop, master). 

# Configuring the deployment process
Now you have to configure Shippable.

- First, go to [Shippable](https://app.shippable.com/) and then go to `github/simian-lab` or `bitbucket/simian`, depending on where your repo is.
- Click on `Sync Repos` and then on `Repos`. Search the name of your repo and click `Enable`.
- Create a `shippable.yml` file like this (Remember to replace `PLACE_SOURCE_CODE_URL_HERE` with the Source Code URL from your openshift app:

```
language: php
php:
 - 5.4

script: phpunit UnitTest`

env:
  global:
    - OPENSHIFT_REPO=PLACE_SOURCE_CODE_URL_HERE

before_install:
  - git remote -v | grep ^openshift || git remote add openshift $OPENSHIFT_REPO

after_success:
  - git push -f openshift $BRANCH:master

  # include
branches:
  only:
    - develop
```
- Add a UnitTest.php file like this one:
```PHP
<?php

class UnitTest extends PHPUnit_Framework_TestCase {
  public function testAlwaysTrue() {
    $this->assertEquals(-1, -1);
  }
}
```

After you have your code in OpenShift, you probably won't have a fully working app just yet. You'll need to:

- Add a `post_deploy` hook: Create the file `.openshift/action_hooks/post_deploy`. In there you'll probably want to add a command to copy a file, like so:

`cp $OPENSHIFT_REPO_DIR/stack/openshift-config.php $OPENSHIFT_REPO_DIR/wp-config.php`

- make sure your `openshift-config.php` has the proper MySQL credentials. You can get these in the application page in the OpenShift dashboard.
- If you don't have a standard WordPress install (ie, your `index.php` and your `wp-config.php` are not in the root folder) you need to add an .htaccess to make sure the application responds properly.