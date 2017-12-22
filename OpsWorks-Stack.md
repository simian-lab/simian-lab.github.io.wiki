So, you want to run a new application (either on a production envirorment or a develop one)? Well, you are on the right place, here we will explain how to create and set up an AWS OpsWorks Stack to use as an envirorment for your application, just follow the steps listed here. Also, feel free to expand this guide for future people like you, who need help in this process.

## 1. Create the Stack

This step is simple, simple log into your AWS account, go to OpsWorks, click on "Go to OpsWorks Stacks" and "Add Stack". If you want further details, check [this aws page](http://docs.aws.amazon.com/opsworks/latest/userguide/workingstacks-creating.html), but to sumarize, select "Chef 12 Stack", and mark "Use custom Chef cookbooks" as "Yes". Here we use https://github.com/simian-lab/cookbooks.git as the cookbooks repository URL.


## 2. Create the layer

