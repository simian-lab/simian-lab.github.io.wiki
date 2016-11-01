This guide shows how to set up a SSL certificate for an AWS application and configure wordpress to use HTTPS.

## Set up the certificate

1. On your AWS account, go to "Services -> Certificate Manager". Click on "Getting started", or if you have other certificates, on "Request Certificate".
2. Fill the certificate domain name and request it. It will show you multiple emails where the validation email might arrive.
3. Check the emails for the validation email from AWS. Click on the link on it, and then on the "I Approve" button.
4. Now, on your Elastic Beanstalk envirorment, go to "Configuration -> Network -> Load Balancing" and select the apropiate SSL certificate ID (your domain should appear there if validated)