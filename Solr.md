This page contains all solr related information

# What is Solr
- there is no better description than "open source enterprise search platform", you could find more information [here](http://lucene.apache.org/solr/)

# Solr Instalation
## Solr 6.6.2
This guide describes the installation of solr-6.6.2 on Ubuntu, all commands should be executed as root
- First install java `apt-get install openjdk-8-jre-headless`
- Check if it's working `java -version`
- Download the packages `wget http://mirrors.rackhosting.com/apache/lucene/solr/6.6.2/solr-6.6.2.tgz`
- Extract the installer `tar -xf solr-6.6.2.tgz solr-6.6.2/bin/install_solr_service.sh --strip-components=2`
- Run the installer `bash install_solr_service.sh solr-6.6.2.tgz`
- Check if the service is up `service solr status`
- Create this folder, it's necessary for the core creation `mkdir /var/solr/data/configsets`
- In this version we use the new wp-solr option wich automatically creates the core, so check the [wp-solr-pro documentation](https://github.com/simian-lab/simian-lab.github.io/wiki/Solr#wp-solr) to learn how to achieve this, if you need to create a core manually run `su solr -c "/opt/solr-6.6.2/bin/solr create_core -c Core_Name"` and then restart solr `service solr restart` remember that in order to work, the solr cores needs a proper [schema.xml](http://www.solrtutorial.com/schema-xml.html)
- All the previous version of solr commands still working on 6.6.2, if you need information about how to delete cores, empty indexes or uninstallation [check it out](https://github.com/simian-lab/simian-lab.github.io/wiki/Solr#solr-531)

### Solr Security
- To avoid that anyone could check and modify your indexes you should add a configuration page that requires user and password to execute any action on solr like select, modify or delete your index and cores

*Warning!: Create the cores BEFORE the security changes*

-This guide is really basic you should check the complete [documentation](https://lucene.apache.org/solr/guide/6_6/basic-authentication-plugin.html)

-Check the solr installation folder and create the security file on it `vi /var/solr/data/security.json`

-Add this code on it ```{
"authentication":{
   "blockUnknown": true,
   "class":"solr.BasicAuthPlugin",
   "credentials":{"solr":"IV0EHq1OnNrj6gvRCwvFwTrZ1+z1oBbnQdiVC3otuq0= Ndd7LKvVBAaZIF0QAVi1ekCfAJXr1GGfLtRUXhgrF8c="}
},
"authorization":{
   "class":"solr.RuleBasedAuthorizationPlugin",
   "permissions":[{"name":"security-edit",
      "role":"admin"}],
   "user-role":{"solr":"admin"}
}}```

-This will create a default user called 'solr', with a password 'SolrRocks'

-Changes the permissions over the file `chown solr:solr /var/solr/data/security.json`

-Restart solr `service solr restart`


## Solr 5.3.1
This guide describes the installation of solr-5.3.1 on Ubuntu, all commands should be executed as root
Warning: WP-SOLR no longer run over this version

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

- Sometimes core creation fails, this fix the error `chown -R solr:solr /var/solr/ `

- This will create a core, you could find it in /var/solr/data `su solr -c "/opt/solr-5.3.1/bin/solr create_core -c Core_Name"`

-`service solr restart`

- The solr configuration files are inside /var/solr/data/Core_Name/conf/

- You can access to the solr admin on the URL `www.yoursite.com:8983/solr`

- **More info could be find [Here](https://cwiki.apache.org/confluence/display/solr/Installing+Solr)**

- If you need to delete a core use:

-`su solr -c "/opt/solr-5.3.1/bin/solr delete -c Core_Name"`

- **If you need to clean an core index go to `www.yoursite.com:8983/solr/Core_Name/update?stream.body=%3Cdelete%3E%3Cquery%3E*:*%3C/query%3E%3C/delete%3E&commit=true`**

- If you need to uninstall Solr, these are the commands "Translated to ubuntu"

-`yum remove java-1.7.0-openjdk` or `apt-get purge java-1.7.0-openjdk`

-`service solr stop`

-`rm -rf /var/solr`

-`rm -rf /opt/solr`

-`rm -rf /opt/solr-5.3.1/`

-`rm -rf /etc/init.d/solr `

-`userdel --remove solr`

-`groupdel solr`

# WP-SOLR

Check out the complete [User Guide](https://www.wpsolr.com/guide-category/user-guide/) and the [Videos](https://www.wpsolr.com/guide-category/wpsolr-video-gallery/)

- On the wp-solr "Connect to your index" plugin section set the configuration like this:

-Server Protocol = *http*, Server Host = *localhost* OR *server url without http and /*, Server Port = *8983* (could change), Solr index path = */solr/coreName*, key and secret if you have basic authentication plugin enable

- When you click the save button it will throw an error, follow the steps to end the configuration, check the [video](https://www.wpsolr.com/guide-category/wpsolr-video-gallery/#4536)

- *In the externado project we use a custom schema that could be found [here](https://www.dropbox.com/s/v3a7gtqibsgj9e3/wpsolr-v5.zip?dl=0), also in the [repo](https://bitbucket.org/externado/website/src/910c5fc46977914f27a3bc9381286e61f9acc5cf/stack/solr/wpsolr-v5.zip?at=master&fileviewer=file-view-default)*.

- Wp solr pro can export the plugin configuration, you can find it on the README.md file of the project