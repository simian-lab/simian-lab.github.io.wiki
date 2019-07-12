This page will guide you through the process of setting a single lightsail instance to host a site

## Wordpress

To set a wordpress site on Lightsail, you need to have a ligthsail instance with:

* Apache (with rewrite module and SSL if you need to serve HTTPS)
* PHP (with basic modules like curl and mbstring)
* MySQL
* Varnish
* Git

If you need to have a SSL certificate

* Certbot

To install everyting (except certbot and git) you can use the following bash script

	sudo su
	apt-get update -y
	if ! dpkg -s apache2 >/dev/null; then
	  apt-get install apache2 -y
	fi
	if ! dpkg -s php >/dev/null; then
	  apt-get install php -y
	  apt-get install libapache2-mod-php -y
	  apt-get install php-{curl,mbstring,mysql,xml,gd,memcached,ssh2,zip,imagick} -y 
	fi

	if ! dpkg -s mysql-server >/dev/null; then
	  debconf-set-selections <<< 'mysql-server mysql-server/root_password password s1m14n'
	  debconf-set-selections <<< 'mysql-server mysql-server/root_password_again password s1m14n'
	  apt-get -y install mysql-server
	fi

	if ! dpkg -s varnish >/dev/null; then
	  apt-get install varnish -y
	fi

	a2enmod rewrite
	systemctl enable apache2.service
	systemctl enable mysql.service
	systemctl restart apache2.service
	exit

Once you've installed everything, you need to configure both Apache and Varnish to listen to correct ports (our default config is that varnish recieves the requests on port 80, and forwards them if needed to Apache on port 8080). To do that, follow this steps:
* Modify apache to run on port 8080. For that, change the port on `/etc/apache2/ports.conf` and on the default virtualhost site configuration (if you're using the default, otherwise change it on your specific virtualhost site). That is located on `/etc/apache2/sites-available`. After this, restart apache.
* For security reasons we modified the virtualhost config, please edit your server in the directory `/etc/apache2/sites-available/your-virtualhost.conf`, if you don't have a domain yet, temporary comment the lines ServerName and the lines after the comment _" # Canonical host, domain.com"_. Don't forget to change all the lines that contains the project directory `/var/www/html`

      <VirtualHost *:8080>
        ServerName domain.com
        ServerAlias wordpress
        DocumentRoot /var/www/html
      
        <Directory /var/www/html>
          Options FollowSymLinks
          AllowOverride All
          Require all granted
        </Directory>
      
        <Directory />
          Options FollowSymLinks
          AllowOverride None
        </Directory>
      
        <Location /server-status>
          SetHandler server-status
      
          Require local
      
        </Location>
      
        RewriteEngine On
      
        # Set the log level to warning for all modules
        LogLevel warn
      
        ErrorLog /var/log/apache2/wordpress-error.log
        CustomLog /var/log/apache2/wordpress-access.log combined
      
      
        # Canonical host, domain.com
        RewriteCond %{HTTP_HOST}   !^domain.com [NC]
        RewriteCond %{HTTP_HOST}   !^$
        RewriteRule ^/(.*)$        http://domain.com/$1 [L,R=301]
      
        RewriteCond %{DOCUMENT_ROOT}/system/maintenance.html -f
        RewriteCond %{SCRIPT_FILENAME} !maintenance.html
        RewriteRule ^.*$ /system/maintenance.html [L,R=503]
      </VirtualHost>

* **FOR WORDPRESS**: You will need to allow rewrite to avoid 404 errors, to do that, run `sudo a2enmod rewrite
` and set the `AllowOverride` config to `All` (this is located on `/etc/apache2/apache2.conf` or in your virtualhost custom config, if you're using one different from the default one).
* Modify varnish to run on port 80. For that, change `/etc/default/varnish` config file, and replace port 6081 with 80. You also need to change the systemctl daemon config, to make the varnish run on 80 when you start it. Create a new file `/etc/systemd/system/varnish.service` and add this lines (similar to the ones on `/etc/default/varnish`).

      [Unit]
      Description=Varnish HTTP accelerator
      Documentation=https://www.varnish-cache.org/docs/4.1/ man:varnishd
      
      [Service]
      Type=simple
      LimitNOFILE=131072
      LimitMEMLOCK=82000
      ExecStart=/usr/sbin/varnishd -j unix,user=vcache -F -a :80 -T localhost:6082 -f /etc/varnish/default.vcl -S /etc/varnish/secret -s malloc,256m
      ExecReload=/usr/share/varnish/reload-vcl
      ProtectSystem=full
      ProtectHome=true
      PrivateTmp=true
      PrivateDevices=true

      [Install]
      WantedBy=multi-user.target

* Modify `/etc/varnish/default.vcl` for this one, that holds config for wordpress, as well as an exception to let certbot handle the certificate through varnish

      # A heavily customized VCL to support WordPress
      # Some items of note:
      # - Allows for https (Via X-Forwarded-Proto)
      # - Supports admin cookies for wp-admin
      # - Caches everything
      # - Support for custom error html page
      #
      # Taken from:
      # https://gist.github.com/matthewjackowski/062be03b41a68edbadfc
      #
      # Somewhat influenced by:
      # https://github.com/aahan/wp-server-config/blob/master/varnish/default.vcl
      vcl 4.0;
      import directors;
      import std;
      backend default {
        .host = "127.0.0.1";
        .port = "8080";
      }
      acl purge {
        "localhost";
        "127.0.0.1";
      }
      sub vcl_recv {
        # Only a single backend
        set req.backend_hint = default;
        # Setting http headers for backend
        if(req.http.X-Forwarded-For) {
          set req.http.X-Forwarded-For = req.http.X-Forwarded-For + ", " + client.ip;
        }
        else {
          set req.http.X-Forwarded-For = client.ip;
        }
        # Unset headers that might cause us to cache duplicate infos
        unset req.http.Accept-Language;
        if (req.method == "PURGE") {
          if (!client.ip ~ purge) {
            return (synth(405, "Not allowed."));
          }
          # We use ban instead of purge to support regex purging
          ban("req.http.host == " + req.http.host + " && req.url == " + req.url);
          return (synth(200, "Purged"));
        }
        # Add LetsEncrtypt pass
        if (req.url ~ "^/\.well-known/acme-challenge/") {
          return(pipe);
        }
        # drop cookies and params from static assets
        if (req.url ~ "\.(gif|jpg|jpeg|svg|webp|webm|swf|ttf|css|js|flv|mp3|mp4|pdf|ico|png)(\?.*|)$") {
          unset req.http.cookie;
          set req.url = regsub(req.url, "\?.*$", "");
        }
        # drop tracking params
        if (req.url ~ "\?(utm_(campaign|medium|source|term)|adParams|client|cx|eid|fbid|feed|ref(id|src)?|v(er|iew))=") {
          set req.url = regsub(req.url, "\?.*$", "");
        }
        # pass wp-admin urls
        if (req.url ~ "(wp-login|wp-admin)" || req.url ~ "preview=true" || req.url ~ "xmlrpc.php" || req.url ~ "wp-cron") {
          return (pass);
        }
        # pass wp-admin cookies
        if (req.http.cookie) {
          if (req.http.cookie ~ "(wordpress_|wp-settings-)") {
            return(pass);
          }
          else {
            unset req.http.cookie;
          }
        }
      }
      sub vcl_backend_response {
        # retry a few times if backend is down
        if (beresp.status == 503 && bereq.retries < 3 ) {
          return(retry);
        }
        # unset cookies from backendresponse
        if (!(bereq.url ~ "(wp-login|wp-admin)")) {
          set beresp.http.X-UnsetCookies = "TRUE";
          unset beresp.http.set-cookie;
          set beresp.ttl = 1h;
        }
        # long ttl for assets
        if (bereq.url ~ "\.(gif|jpg|jpeg|swf|svg|webp|webm|ttf|css|js|flv|mp3|mp4|pdf|ico|png)(\?.*|)$") {
          set beresp.ttl = 365d;
        }
        if (bereq.http.Cookie ~ "(UserID|_session)") {
          # if we get a session cookie... caching is a no-go
          set beresp.http.X-Cacheable = "NO:Got Session";
          set beresp.uncacheable = true;
          return (deliver);
        }
          elseif (beresp.ttl <= 0s) {
          # Varnish determined the object was not cacheable
          set beresp.http.X-Cacheable = "NO:Not Cacheable";
          set beresp.uncacheable = true;
          return (deliver);
        }
        elseif (beresp.http.set-cookie) {
          # You don't wish to cache content for logged in users
          set beresp.http.X-Cacheable = "NO:Set-Cookie";
          set beresp.uncacheable = true;
          return (deliver);
        }
        elseif (beresp.http.Cache-Control ~ "private") {
          # You are respecting the Cache-Control=private header from the backend
          set beresp.http.X-Cacheable = "NO:Cache-Control=private";
          set beresp.uncacheable = true;
          return (deliver);
        }
        else {
          # Varnish determined the object was cacheable
          set beresp.http.X-Cacheable = "YES";
          set beresp.uncacheable = false;
          # Set how long Varnish will keep it
          set beresp.ttl = 15m;
          # marker for vcl_deliver to reset Age:
          set beresp.http.magicmarker = "1";
        }
        set beresp.grace = 1w;
      }
      sub vcl_hash {
        if ( req.http.X-Forwarded-Proto ) {
          hash_data( req.http.X-Forwarded-Proto );
        }
      }
      sub vcl_deliver {
        # oh noes backend is down
        if (resp.status == 503) {
          return(restart);
        }
        if (resp.http.magicmarker) {
          # Remove the magic marker
          unset resp.http.magicmarker;
          # By definition we have a fresh object
          set resp.http.age = "0";
        }
        if (obj.hits > 0) {
          set resp.http.X-Cache = "HIT";
        }
        else {
          set resp.http.X-Cache = "MISS";
        }
        set resp.http.Access-Control-Allow-Origin = "*";
      }
      sub vcl_hit {
        if (req.method == "PURGE") {
          return(synth(200, "OK"));
        }
      }
      sub vcl_miss {
        if (req.method == "PURGE") {
          return (synth(404, "Not cached"));
        }
      }

* Reload the systemctl daemon and restart varnish

      sudo systemctl daemon-reload
      sudo systemctl restart varnish

You can check the services are running on the correct port with `sudo netstat -tulpn`. You may want to check out the [PHP Deployment tools guide](https://github.com/simian-lab/simian-lab.github.io/wiki/Deployment-Tools) and the [Lightsail SSL setup guide](https://github.com/simian-lab/simian-lab.github.io/wiki/Setting-up-SSL-(AWS-Lightsail---Stand-alone-server))

Here are some links we used on this process:
* https://www.techrepublic.com/article/how-to-speed-up-apache-with-varnish-http-cache/
* https://www.varnish-software.com/wiki/content/tutorials/varnish/varnish_ubuntu.html
* https://docs.varnish-software.com/tutorials/hitch-letsencrypt/

