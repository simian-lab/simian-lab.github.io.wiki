We've talked a bit about setting up HTTPS on a Wordpress site that's hosted on AWS Opsworks service [on this guide](https://github.com/simian-lab/simian-lab.github.io/wiki/Setting-up-SSL-(AWS---Wordpress)), but if you're using Lightsail or a stand-alone server that uses apache, the process is a bit diferent.

## Getting the certificate
[This guide](https://medium.com/unicorn-supplies/ssl-for-aws-lightsail-wordpress-8053359a774f) gives a good run through of the process, but basically, you can get `letsencrypt` and use it to generate a certificate on the app root.

## Telling Apache about the Certificate
Next, you'll need to make sure the ssl port (443) directs the traffic accordingly. Usually, Apache has a virtualhost file that's configured to serve HTTPS, just change the route of the certificate
```
SSLCertificateFile "/etc/letsencrypt/live/YOUR_DOMAIN_NAME/cert.pem"
SSLCertificateKeyFile "/etc/letsencrypt/live/YOUR_DOMAIN_NAME/privkey.pem"
SSLCertificateChainFile "/etc/letsencrypt/live/YOUR_DOMAIN_NAME/fullchain.pem"
```

Also, change your default virtualhost `ServerName` to your domain, both in the ssl virtualhost config and the default virtualhost config. After that, enable the ssl site with `a2ensite default-ssl.conf` , enable ssl module for Apache with `a2enmod ssl` and restart Apache.

Here are some useful links we used to make this guide:
* https://www.digitalocean.com/community/tutorials/how-to-use-certbot-standalone-mode-to-retrieve-let-s-encrypt-ssl-certificates-on-ubuntu-16-04
* https://community.letsencrypt.org/t/ssl-on-ubuntu-16-04-with-apache-and-varnish/62500/9