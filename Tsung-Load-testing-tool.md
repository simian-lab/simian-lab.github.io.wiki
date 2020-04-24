This article is about [Tsung](http://tsung.erlang-projects.org/) a very useful tool for stress and load tests

# Installation & Use
  * [Here](https://sarojqaengineer.wordpress.com/2015/10/06/tsung-installation-ubuntu/) is a post about the installation, we will copy paste all the steps just in case, the [official](http://tsung.erlang-projects.org/user_manual/installation.html) installation is way more complicated than this
  * Install in ubuntu 16.04 machine, it's highly recommended to use a EC2 instance because of the network and memory necessities
  * Install Erlang dependencies and other packages required for building reports:
     * `sudo apt-get install erlang-nox`
     * `sudo apt-get install erlang gnuplot libtemplate-perl`
  * Install tsung:
     * `wget http://tsung.erlang-projects.org/dist/tsung-1.6.0.tar.gz`
     * `tar zxvf tsung-1.6.0.tar.gz`
     * `cd tsung-1.6.0`
     * `./configure`
     * `make`
     * `sudo make install`
  * Check the version of tsung installed on your system
     * `tsung -v`
  * Use [this](https://drive.google.com/file/d/164_dt8wsk-cqXTrEuCrnvCyX_brCMw2m/view) example file
  * Find all the documentation to understand the config file [here](http://tsung.erlang-projects.org/user_manual/conf-file.html)
  * We use the parameter `?q_random=%%ts_user_server:get_unique_id%%` on the urls to pass through varnish because they are "different" request that isn't cached
  * Run the test
     * `tsung -f /path/example.xml start`
  * To check the logs you need to compile them first:
     * Go to the directory that the console prints `cd ~/.tsung/log/20150923-1239`
     * Generate graphical Report `/usr/lib/tsung/bin/tsung_stats.pl`
     * Run the report.html in a browser
     * For practical uses we installed an apache server and link it to the log folder:
         * `sudo apt-get install apache2`
         * `sudo service apache2 restart`
         * `sudo rm -rf /var/www/html/`
         * `sudo ln -s /home/ubuntu/.tsung/log /var/www/html`

# Extra tools
 These are some extra tools that could be used for testing:
  * https://gettaurus.org/
  * https://github.com/Blazemeter/taurus
  * https://gatling.io/
  * https://locust.io/
    