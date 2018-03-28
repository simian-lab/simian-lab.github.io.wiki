[Varnish Cache](https://varnish-cache.org/) is a web application accelerator also known as a caching HTTP reverse proxy. You install it in front of any server that speaks HTTP and configure it to cache the contents.

![Varnish](https://www.htpcguides.com/wp-content/uploads/2015/09/wordpress-varnish-cache-configuration-diagram.png)

Basically Varnish saves on its cache a copy of each request and uses to reduce the load of the server. We use it always because it improves the performance of our sites. So it's important you know how it works.

First you are going to need to install Varnish. For that you can follow [this](https://code.tutsplus.com/es/tutorials/optimizing-wordpress-with-varnish-and-w3-total-cache--cms-21136) guide. And if you are using WordPress you should take a look to [this](https://gist.github.com/matthewjackowski/062be03b41a68edbadfc) VCL configuration. We've been using it for a while.

You can test your vcl file by using `varnishd -C -f /path/to/mysetup.vcl`.

If you followed the guide but Varnish is not working maybe [this](https://gist.github.com/matthewjackowski/062be03b41a68edbadfc) can help you.  Also, maybe you want to uninstall Varnish and install it again from scratch. You can uninstall it with [these](http://installion.co.uk/ubuntu/xenial/universe/v/varnish/uninstall/index.html) commands.

Finally, if you want to know if Varnish is working you can use [this](http://www.isvarnishworking.com/) tool.