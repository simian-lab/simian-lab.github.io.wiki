# Create Beanstalk
1. First you have to end the openshift configuration, please follow [this](Adding-an-existing-WordPress-project-to-OpenShift) steps for that.

2. Now logged in the console of AWS, click the Beanstalk button
![Select Beanstalk](http://i.imgur.com/ZYQ5O4Q.png)

3. CLick create new application
![Create New application](http://i.imgur.com/X33dRk6.png)

4. Place a name without spaces or uppercase
![](http://i.imgur.com/2rOt7Ir.png)

5. In the next step click "create web server"

6. Set this configuration
![](http://i.imgur.com/rFoyKH1.png)
![](http://i.imgur.com/jT25F43.png)

7. Always check the name
![](http://i.imgur.com/pSF846I.png)

8. Check this option
![](http://i.imgur.com/xJWx24R.png)

9. And set the health reporting as basic
![](http://i.imgur.com/mHK0n0S.png)

10. Keep the environment tags by default and click next

11. Set "root" as username and alphanumeric password, save this password
![](http://i.imgur.com/O4OrwXH.png)

12. In the review window click Launch, if a warning like
![](http://i.imgur.com/Kfmer9s.png)
Just click save

# Shippable configuration
In the shippable.yml copy the file of another project like ["Viviendo en el Exito"](https://bitbucket.org/simian/viviendo-en-el-exito/src/3cd444e268bec47387c307f1d74c0190e0c0de1b/shippable.yml?at=master&fileviewer=file-view-default)
Take extremely care changing this file, make sure the OPENSHIFT_REPO constant is pointing fine, and replace the name of the project everywhere.
Also, remember to use your specific AWS user (if you have to create a new one, name it "shippable" and grant him access to CloudFront, Elastic Beanstalk and S3). If you had to chage the `AWSAccessKeyId` on the `shippable.yml`, remember to encript your AWS secret key, you can do this by going to the `settings` menu on the project on shippable, and then on the section Encript Env Vars, put it like this and click on encrypt, then copy this `secure` line and paste it on your `shippable.yml` on `env: global:`.
![encript env vars](http://i.imgur.com/PIrxR38.png?1)
### Important configuration
Reply the changes of the next [commit](https://bitbucket.org/simian/el-bus-de-la-victoria/commits/40113c523e763e4e23aa2602b7719265594421a7), take care about the DB_PASSWORD you specified before 

# Configuring CloudFront

1. In the W3 Total Cache General Settings on wordpress, go to the CDN section, enable it and select the `Amazon CloudFront` option, from `Push(Mirror)`. Then save all settings.
![](http://i.imgur.com/SsugjfW.png)

2.  Now on the CDN section  
![](http://i.imgur.com/ymn4vLF.png)  
Create a new distribution, and place the next information, check in the AWS CloudFront console for your distribution information  
![](http://i.imgur.com/0gKAtCC.png)  
you can ask Ivan for the keys

3. Now on the behaviors section click the checkbox and edit  
![](http://i.imgur.com/2BbfgVj.png)

4. Set this configurations and save  
![](http://i.imgur.com/TevhJdz.png)

5. Wait until all this end to load, it will take some time