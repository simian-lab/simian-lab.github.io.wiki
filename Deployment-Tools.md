# PHP deployment Script

In some cases, install a tool like jenkins, shippable or pipelines is just too complicated for a small project. Use this option to install a continuous integration through a php script and saving time.

1.  Copy [THIS](https://bitbucket.org/simian/andesco/src/379702bcab27be426e1bdc629cac0b33e0767324/dep-078f40fa23e0672777adc7c05d4773dd.php?at=master&fileviewer=file-view-default) script on the root folder of your project.
2. Create a ssh access key on the server you want to use `ssh-keygen -t rsa`.
3. Use that key on Github/Bitbucket to gain read-only access to the repository.
4. Clone through git the repository on the folder you want to use (normally `/var/www/` or `/var/www/html/`)
5. Change all the permissions to write in the project folder (This is important for apache to load the git commands) `sudo chmod o+rw -R /path-to/project/`
6. Copy the ssh access key you create on step 2 into the apache www (even if your webroot is in `/var/www/html/`, the ssh keys should be on `/var/www/.ssh` folder) `sudo cp ~/.ssh/id_rsa /var/www/.ssh/; sudo cp ~/.ssh/id_rsa.pub /var/www/.ssh/;` Note: Make sure that both keys maintain the same permissions they had at their original directory. 
7. Set the owner to apache `sudo chown -R www-data:www-data /var/www/`
8. Add a Bitbucket Webhook pointing to the script in the server that triggers with _"Repository push"_ Example: https://your.domain.com/deployment-script.php
9. Make sure you do a pull with the `www-data` user, so it adds the bitbucket fingerprint to known hosts for that user, you can do that with `sudo -H -u www-data bash -c 'git pull'`.

That's all the configuration you'll need in order to make it work, here you got some additional step notes:
* The script has a large name for security reasons
* You could change the branch deployed with the constant `$_branch`
* The constant `$_log` defines the name of the log file
* The var `$event_payload` recieves the json body from Bitbucket Webhook post
* Read about bitbucket Webhooks [here](https://confluence.atlassian.com/display/BITBUCKET/Manage+Webhooks) & event payloads send by Bitbucket [here](https://confluence.atlassian.com/bitbucket/event-payloads-740262817.html)
* There are some ways to improve the script, like setting a difference between Prod and Dev, or making a full log of the changes with the bitbucket payload information