Note:
In order to do this you should already have an OpenShift account and you should already have access to Simian's domain.

This instructions are for existing GitHub or BitBucket projects. New projects have somewhat different considerations.

# Creating the app
This is simple enough. Just create a new application with a PHP 5.4 cartridge. You need to leave the _Source Code_ field blank, you'll sync the repo in the next step.

Afterwards, add a MySQL 5.5 cartridge as well.

# Adding the repo
You need to add a new remote on your local git client (Repository->Add Remote in SourceTree). After adding it you'll need to sync your local `master` branch to the `openshift master` branch. To do this you can pull `openshift master` into your local `master`, resolve any conflicts (usually preffering local to remote changesets) and pushing back to `openshift master`.

Make sure the OpenShift stuff (namely the .openshift folder) is in all the important branches (develop, master). Afterwards, make sure you push to both BitBucket/Github and OpenShift.

# Configuring the deployment process
After you have your code in OpenShift, you probably won't have a fully working app just yet. You'll need to:

- Add a `post_deploy` hook: Create the file `.openshift/action_hooks/post_deploy`. In there you'll probably want to add a command to copy a file, like so:

`cp $OPENSHIFT_REPO_DIR/stack/openshift-config.php $OPENSHIFT_REPO_DIR/wp-config.php`

- make sure your `openshift-config.php` has the proper MySQL credentials. You can get these in the application page in the OpenShift dashboard.
- If you don't have a standard WordPress install (ie, your `index.php` and your `wp-config.php` are not in the root folder) you need to add an .htaccess to make sure the application responds properly.
