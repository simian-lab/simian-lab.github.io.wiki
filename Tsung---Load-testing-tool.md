This article is about [Tsung](http://tsung.erlang-projects.org/) a very useful tool for stress and load tests

# Installation
  * [Here](https://sarojqaengineer.wordpress.com/2015/10/06/tsung-installation-ubuntu/) is a post about the installation, we will copy paste all the steps just in case, the [official](http://tsung.erlang-projects.org/user_manual/installation.html) installation is way too complicated than this
  * Install in ubuntu 16.04 machine, it's highly recommended to use a EC2 instance because of the network and memory necessities
  * Install Erlang dependencies and other packages required for building reports:
     * `apt-get install erlang gnuplot libtemplate-perl`
  * Install tsung:
     * `wget http://tsung.erlang-projects.org/dist/tsung-1.6.0.tar.gz`
     * `tar zxvf tsung-1.6.0.tar.gz`
     * `cd tsung-1.6.0`
     * `./configure`
     * `make`
     * `make install`