This guide shows how to set up a SSL certificate for an AWS application and configure wordpress to use HTTPS.

## Set up the certificate

1. On your AWS account, go to "Services -> Certificate Manager". Click on "Getting started", or if you have other certificates, on "Request Certificate".
2. Fill the certificate domain name and request it. It will show you multiple emails where the validation email might arrive.
3. Check the emails for the validation email from AWS. Click on the link on it, and then on the "I Approve" button.
4. Now, on your Elastic Beanstalk envirorment, go to "Configuration -> Network -> Load Balancing" and select the apropiate SSL certificate ID (your domain should appear there if validated)

When you have the certificate, you should be able to see the page on HTTPS with a yellow lock. That means the certificate is ok, but the page is still loading things on HTTP (like images, JS and CSS). For any site, you should make sure you load all the resources on HTTPS for the green lock to show up.

## Redirects on Wordpress

On wordpress you need to change your site url so it fetches all the resources on HTTPS. To do so, place this on your wp-config.php.

    define('WP_HOME','https://mysite.com');
    define('WP_SITEURL','https://mysite.com');

This lines are used to force SSL on the admin (and correct the too many redirects). They also go on the wp-config.php

    define('FORCE_SSL_ADMIN', true);
    if (strpos($_SERVER['HTTP_X_FORWARDED_PROTO'], 'https') !== false)
       $_SERVER['HTTPS']='on';

For easier testing and avoid breaking the site, you can place those sentences on an if and control them with envirorment variables

    if($_SERVER['SSL_ENABLE'] == 'yes'){
	define('WP_HOME', $_SERVER['HOME_URL']);
	define('WP_SITEURL', $_SERVER['HOME_URL']);

	//SSL 
	define('FORCE_SSL_ADMIN', true);
	if (strpos($_SERVER['HTTP_X_FORWARDED_PROTO'], 'https') !== false)
	       $_SERVER['HTTPS']='on';
    }

On AWS, EB and Cloudflare, I found [this solution](http://serverfault.com/questions/304621/endless-redirect-loop-with-aws-elb-and-wordpress-site-using-wordpress-https-plug) and it worked, so if you found the "Too may redirects" problem still, try to replace the HTTP_X_FORWARDED_PROTO validation for this one

    /** Detect if SSL is used. This is required since we are
    terminating SSL either on CloudFront or on ELB */
    if (($_SERVER['HTTP_CLOUDFRONT_FORWARDED_PROTO'] == 'https') OR ($_SERVER['HTTP_X_FORWARDED_PROTO'] == 'https'))
    {$_SERVER['HTTPS']='on';}

Also, for the `.htaccess` you can put this line to force the HTTPS for all the side (the first line is to tell AWS that the https is being used, so it stops redirecting itself). Make sure you put these lines INSIDE the `IfModule mod_rewrite.c`, before all the wordpress stuff.
    
    SetEnvIfNoCase X-FORWARDED-PROTO "^https$" HTTPS
    RewriteCond %{HTTP:X-Forwarded-Proto} ^http$
    RewriteRule .* https://%{HTTP_HOST}%{REQUEST_URI} [R=301,L]

## Important considerations

On AWS, requests are handled by the load balancer, which then sends the request through port 80 to the EC2 instance. On several proyects we usually implement a varnish service to catch those requests and serve cache if able, but varnish can mes up the redirection process. In such cases, you must still manage the redirect through apache (via .htaccess) and let those http request pass through varnish, not answer them by cache. Check the header X-FORWARDED-PROTO that AWS puts.
