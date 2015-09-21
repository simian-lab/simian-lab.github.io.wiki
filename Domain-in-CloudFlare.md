If you want to add a new domain name in CloudFlare to replace your heroku/openshift default URL you should follow the next steps

# Heroku
1. First you have to end the configuration of your [heroku](Upload-a-JS-app-on-Heroku) app
2. Logged in the index page of [Cloud Flare](https://www.cloudflare.com) 
3. Go to the "DNS" button on the top
4. Change the "A" option on the left to "CNAME"
5. In the "name" input set the subdomain name you want for your app
6. In the "Domain name" input, place the URL heroku gives to you on the settings of your app (your-app-name.herokuapp.com)
7. Click the "Add record" button in Cloud Flare
8. On heroku, click the "Add domain" button on the settings section
9. Place the URL of the subdomain you set in Cloud Flare (your-app-name.simianlab.com for example)


# OpenShift
1. First you have to end the configuration of your [OpenShift](Adding-an-existing-WordPress-project-to-OpenShift) app
2. Logged in the index page of [Cloud Flare](https://www.cloudflare.com) 
3. Go to the "DNS" button on the top
4. Change the "A" option on the left to "CNAME"
5. In the "name" input set the subdomain name you want for your app
6. In the "Domain name" input, place the URL OpenShift gives to you on the index of your app (your-app-name-simian.rhcloud.com for example)
7. Click the "Add record" button in Cloud Flare
8. On OpenShift, click the "change alias" link on the index of your app
9. Paste the URL of the subdomain you set in Cloud Flare (your-app-name.simianlab.com for example) and save