To ensure the security is optimal for a Wordpress installation, there are a couple of consiferations that you need to apply to ensure good security. This considerations are taken from [Hardening Wordpress](https://codex.wordpress.org/Hardening_WordPress)

1. Make sure all the wordpress core folders (wp-admin and wp-include) and plugins/themes folder (wp-content), as well as configuration files (/stack, /.ebextensions) have according file permission (only writable from your user account). To do this, simply run `find /path/to/your/wordpress/install/ -type d -exec chmod 755 {} \;` for folders, and `find /path/to/your/wordpress/install/ -type f -exec chmod 644 {} \;` for files. On Openshift, you have to leave exec permission for any action_hooks you put, otherwise they wont work (with `chmod u=rx file`).

2. Limit the access to `wp-includes` folder from the `.htaccess` with this

>      # Block the include-only files.
>      <IfModule mod_rewrite.c>
>      RewriteEngine On
>      RewriteBase /
>      RewriteRule ^wp-admin/includes/ - [F,L]
>      RewriteRule !^wp-includes/ - [S=3]
>      RewriteRule ^wp-includes/[^/]+\.php$ - [F,L]
>      RewriteRule ^wp-includes/js/tinymce/langs/.+\.php - [F,L]
>      RewriteRule ^wp-includes/theme-compat/ - [F,L]
>      </IfModule>
>      # BEGIN WordPress

3. Block the access to `wp-config.php` fron the `.htaccess`. Place this at the beginning of the file.

>      <files wp-config.php>
>      order allow,deny
>      deny from all
>      </files>

Now, if the envirorment is on AWS Elastic Beanstalk, Amazon automatically creates Security Groups to restrict the ports that the instance is allowed to use ( the load balancer has port 80 and 443 open, the RDS database 3306 and the EC2 instance the 80 and 43) so you should not worry about that.

Additionally you should implement HTTPS and force SSL login throught wp-admin. You can check out [Setting up SSL (AWS Wordpress)]
