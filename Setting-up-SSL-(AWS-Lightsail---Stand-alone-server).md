We've talked a bit about setting up HTTPS on a Wordpress site that's hosted on AWS Opsworks service [on this guide](https://github.com/simian-lab/simian-lab.github.io/wiki/Setting-up-SSL-(AWS---Wordpress)), but if you're using Lightsail or a stand-alone server that uses apache, the process is a bit diferent.

Please before start this guide enable the **HTTPS port 443** on the network panel of your Lightsail instance

## Getting the certificate

Before you get the certificate, make sure your site is responding to the HTTP address of the domain you want to request the certificate.

We will need Certbot to generate the certificate, if you've followed [this Lightsail guide](https://github.com/simian-lab/simian-lab.github.io/wiki/Lightsail-Single-Instance-Site), you should have the correct varnish config to let Certbot make the validations through varnish.

To get the certificate:
* Install Certbot

      sudo add-apt-repository ppa:certbot/certbot
      sudo apt-get update
      sudo apt-get install certbot

* Get the certificate only (replace {{YOUR_DOMAIN}} with your corresponding domain and {{ROOT_PATH}} with your site's path, by default it should be `/var/www/html/` ). You can add more domains if you add another `-d {{OTHER_DOMAIN}}` to the command (for example, if you need www.*) 

      sudo certbot certonly -d {{YOUR_DOMAIN}} --authenticator webroot -w {{ROOT_PATH}}

* Ensure the certificate auto renewal: For this, just run this command and make sure the certificate can be renewed properly (certbot handles the cron to renew the certificates)

      sudo certbot renew --dry-run

## Telling Apache about the Certificate
Next, you'll need to make sure the ssl port (443) directs the traffic accordingly. Usually, Apache has a virtualhost file that's configured to serve HTTPS (located on `/etc/apache2/sites-available/default-ssl.conf`), just change the route of the certificate
```
SSLCertificateFile "/etc/letsencrypt/live/YOUR_DOMAIN_NAME/cert.pem"
SSLCertificateKeyFile "/etc/letsencrypt/live/YOUR_DOMAIN_NAME/privkey.pem"
SSLCertificateChainFile "/etc/letsencrypt/live/YOUR_DOMAIN_NAME/fullchain.pem"
```
Remember you need to enable this site if is not enabled(with `a2ensite YOUR_SITE_CONF_FILE`, usually `a2ensite default-ssl`)

**IF YOU USE VARNISH:** Remember that varnish should be on port 80 (if you followed [this lightsail guide](https://github.com/simian-lab/simian-lab.github.io/wiki/Lightsail-Single-Instance-Site)), so you need to send the traffic to varnish instead of serving it directly. To do that, remove the line `DocumentRoot` and put this on your ssl virtualhost config.

```
ProxyPreserveHost On
ProxyPass / http://127.0.0.1:80/
ProxyPassReverse / http://127.0.0.1:80/
RequestHeader set X-Forwarded-Port "443"
RequestHeader set X-Forwarded-Proto "https"
```

After that, and before you restart apache to take your config, run this commands (you can also run `apachectl configtest` to make sure your virtualhost syntaxis is correct)

```
sudo a2enmod ssl
sudo a2enmod headers
sudo a2enmod proxy
sudo a2enmod proxy_http
```
**IF IT'S A WORDPRESS,** remember to also set your `siteurl` and `home` options to the HTTPS url of your site (those options are on `wp_options` table) or all your required assets will load on HTTP and break your site. Also, sometimes you can get stuck on a redirect loop, becuase wordpress will try to set the correct protocol even if it's there already, so in order to fix that you must put this lines on your corresponding `wp-config.php`

```
if ( isset( $_SERVER['HTTP_X_FORWARDED_PROTO'] ) && 'https' == $_SERVER['HTTP_X_FORWARDED_PROTO'] ) {
  $_SERVER['HTTPS'] = 'on';
}
```

**Finally**, change your default virtualhost `ServerName` to your domain, both in the ssl virtualhost config and the default virtualhost config. After that, enable the ssl site with `a2ensite default-ssl.conf` , enable ssl module for Apache with `a2enmod ssl` and restart Apache.

Here are some useful links we used to make this guide:
* https://www.digitalocean.com/community/tutorials/how-to-use-certbot-standalone-mode-to-retrieve-let-s-encrypt-ssl-certificates-on-ubuntu-16-04
* https://community.letsencrypt.org/t/ssl-on-ubuntu-16-04-with-apache-and-varnish/62500/9