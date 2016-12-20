This page contains all solr related information

#What is Solr
- there is no better description than "open source enterprise search platform", you could find more information [here](http://lucene.apache.org/solr/)

#Solr Instalation
This guide describes the installation of solr-5.3.1 on Ubuntu, all commands should be executed as root

- You need to have installed apache and now install java with the following commands

-`add-apt-repository ppa:webupd8team/java -y`

-`apt-get -y -q update`

- This command is useful to avoid the license agreedment

-`echo oracle-java8-installer shared/accepted-oracle-license-v1-1 select true | sudo /usr/bin/debconf-set-selections`

-`apt-get -y -q install oracle-java8-installer`

- Now download solr-5.3.1 on a tmp dir

-`wget http://archive.apache.org/dist/lucene/solr/5.3.1/solr-5.3.1.tgz -P /tmp`

- Uncompress the installation file

-`tar xzf /tmp/solr-5.3.1.tgz solr-5.3.1/bin/install_solr_service.sh -C /tmp --strip-components=2`

- Enable Execution on the installation file

-`chmod +x ~/install_solr_service.sh`

- This will execute the installation file to create all solr related (services, conf files, users, groups, etc...)

-`bash ~/./install_solr_service.sh /tmp/solr-5.3.1.tgz`

-solr core

-`su solr -c "/opt/solr-5.3.1/bin/solr create_core -c indexEn"`

-`su solr -c "/opt/solr-5.3.1/bin/solr create_core -c indexEs"`

-`su solr -c "/opt/solr-5.3.1/bin/solr create_core -c indexFr"`

-wp-solr configuration files

-`cp /vagrant/stack/solr/solrconfig.xml /var/solr/data/indexEn/conf/`

-`cp /vagrant/stack/solr/schema.xml /var/solr/data/indexEn/conf/`

-`cp /vagrant/stack/solr/solrconfig.xml /var/solr/data/indexEs/conf/`

-`cp /vagrant/stack/solr/schema.xml /var/solr/data/indexEs/conf/`

-`cp /vagrant/stack/solr/solrconfig.xml /var/solr/data/indexFr/conf/`

-`cp /vagrant/stack/solr/schema.xml /var/solr/data/indexFr/conf/`

-`cp /vagrant/stack/solr/solrconfig.xml /opt/solr-5.3.1/example/files/conf/`

-`cp /vagrant/stack/solr/schema.xml /opt/solr-5.3.1/example/files/conf/`

-`service solr restart`