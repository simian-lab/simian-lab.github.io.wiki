So, you want to run a new application (either on a production envirorment or a develop one)? Well, you are on the right place, here we will explain how to create and set up an AWS OpsWorks Stack to use as an envirorment for your application, just follow the steps listed here. Also, feel free to expand this guide for future people like you, who need help in this process. Keep in mind most of the tips listed here are meant for a WORDPRESS site, so others would apply for other sites.

## 1. Create the Stack

This step is simple, simple log into your AWS account, go to OpsWorks, click on "Go to OpsWorks Stacks" and "Add Stack". If you want further details, check [this aws page](http://docs.aws.amazon.com/opsworks/latest/userguide/workingstacks-creating.html), but to sumarize, select "Chef 12 Stack", and mark "Use custom Chef cookbooks" as "Yes". Here we use https://github.com/simian-lab/cookbooks.git as the cookbooks repository URL.

IMPORTANT: On "Default operating system", choose "Ubuntu 16.04 LTS", the recipies we use are meant to use that one.

## 2. Create the layer

On your new created stack, press the "Add layer" button, or go to the "Layers" menu and add a new one. 
Basics of layers are on [this aws page](http://docs.aws.amazon.com/opsworks/latest/userguide/workinglayers-basics.html). When created, you need to to go to "Recipes" and add the proper ones (if you're unsure which one to use, read what they do on https://github.com/simian-lab/cookbooks, or guide yourself with an existing project similar to the one you're setting up). For example, usually our wordpress sites use wordpress::deploy, wordpress::default and wordpress::multiserver on setup, and wordpress::deploy on deploy, these installs the required dependencies on the instances on start, and executes the necessary commands for the deploys. 

Remember to select the proper security groups (if you're gonna interact with things outside the stack, for example, a RDS database instance or an EFS).

Also you may need to add a new Load Balancer on this step. On this step, if you need HTTPS, set the listener from port 443 to the according port on the instances (usually port 80) and later, select the apropiate certificate (to generate a SSL certificate, check [this wiki page](https://github.com/simian-lab/simian-lab.github.io/wiki/Setting-up-SSL-(AWS---Wordpress)). Make sure you set the appropiate security groups for the load balancer and, be sure to change the HealthCheck on the Loader to ping TCP:80 (if you leave it to ping HTTP, since we use a virtualhost on the instance, it will give the loader a 301 status code, which it will interpret as if the site is down, and throw error 503 "503 Service Unavailable: Back-end server is at capacity" to the page).

IMPORTANT: When you create a Wordpress stack,add this on the "Custom JSON"

    {
      "apache" : {
        "mpm" : "prefork",
        "listen" : ["*:8080", "*:443"]
      },
      "php" : {
        "directives" : {
          "variables_order" : "EGPCS"
        }
      }
    }

IMPORTANT: Remember, if you use an external RDS, it's usually best if you leave the RDS instances on the SAME Availability Zone as the stack instances (for example, both being in us-west-a)

## 3. Create the App
In here, just as you added the layer, on the "Apps" menu, click on "Add App".
Basic on Apps can be read [on this aws page](http://docs.aws.amazon.com/opsworks/latest/userguide/workingapps.html). The important stuff here is make sure you fill the Repository URL with your project repo url, and place a ssh key to access said repo. Also remember to place the Envirorment variables you'll need your instances to have (For example, wordpress needs DB_HOST, DB_USER, DB_NAME and DB_PASSWORD) and add the Domain properly.

IMPORTANT: on the "Repository SSH Key" field, be sure to add the complete PRIVATE key, and to add the associate public key to the repo on bitbucket/github, if you don't, the instance start will fail to setup (don't forget to add the comments too, look at [this stackoverflow issue](https://stackoverflow.com/questions/16226484/what-are-the-requirements-for-aws-opsworks-ssh-keys) )

## 4. Add an Instance

Now if everything is working well, add an instance on "Instances" (create a small one to begin with, later you can add a bigger one) and hit the start button on it. If you have an error on boot or setup, check the logs, it's linked on the error text.

IMPORTANT: In Wordpress, if you have a permalink structure set, you may get 404 errors on the pages if there is no .htaccess file with Wordpress line, so in case it's excluded you need to remove it from the .gitignore file.
