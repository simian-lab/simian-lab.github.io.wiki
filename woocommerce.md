Woocommerce is a WordPress plugin to manage e-commerce. It offers ways to manage products, a shopping cart, shipping orders and billing.

To set it up locally, just clone the project and set up a virtualHost on your machine that points to the directory where you have the project.

For example, clone the repository to /Documents/woocommerce

Then, go to `/etc/hosts` and add this line:

`127.0.0.1      mywoocommerce.local`

Now, create a file on`/etc/apache2/sites-available` named woocommerce.
Put in there something like this:

> <VirtualHost *:80>
>   ServerAdmin pablo@puntomob.com
>   DocumentRoot "/home/pablo/Documentos/woocommerce"
>   ServerName mywoocommerce.local


>   CustomLog "/home/pablo/Documentos/logs/woocommerce/access.log" common
>   ErrorLog "/home/pablo/Documentos/logs/woocommerce/error.log"

>   <Directory "/home/pablo/Documentos/woocommerce">
>   Options Indexes FollowSymLinks
>   AllowOverride All
>   Order allow,deny
>   Allow from all
>   </Directory>
> </VirtualHost>

Make sure you point ot the right directory where you cloned the proyect. Now, enable the site with `sudo a2ensite mywoocommerce` and now, the WordPress isntall with woocommerce should be available on mywoocommerce.local.