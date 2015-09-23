# Create Beanstalk
1. First you have to end your openshift configuration to your already running [WordPress](Adding-an-existing-WordPress-project-to-OpenShift) site

2. Now logged in the console of AWS click the Beanstalk button
![Select Beanstalk](http://i.imgur.com/ZYQ5O4Q.png)

3. CLick create new application
![Create New application](http://i.imgur.com/X33dRk6.png)

4. Place a name without spaces or uppercase
![](http://i.imgur.com/2rOt7Ir.png)

5. In the next step click "create web server"

6. Set this configuration
![](http://i.imgur.com/rFoyKH1.png)
![](http://i.imgur.com/jT25F43.png)

7. Always check the name
![](http://i.imgur.com/pSF846I.png)

8. Check this option
![](http://i.imgur.com/xJWx24R.png)

9. And set the health reporting as basic
![](http://i.imgur.com/mHK0n0S.png)

10. Keep the environment tags by default and click next

11. Set "root" as username and alphanumeric password, save this password
![](http://i.imgur.com/O4OrwXH.png)

12. In the review window click Launch, if a warning like
![](http://i.imgur.com/Kfmer9s.png)
Just click save

# Shippable configuration
In the shippable.yml place the next config
    `language: php

php:
 - 5.4

env:
  global:
    - OPENSHIFT_REPO=ssh://560010a289f5cfefa400001e@busdelavictoria-simian.rhcloud.com/~/git/busdelavictoria.git/
    - APP_NAME=el-bus-de-la-victoria
    - EB_TOOLS_DIR=/tmp/eb_tools EB_VERSION=AWS-ElasticBeanstalk-CLI-2.6.3 EB_TOOLS=$EB_TOOLS_DIR/$EB_VERSION
    - EB_TOOLS=$EB_TOOLS_DIR/$EB_VERSION
    - RDS_HOSTNAME=127.0.0.1 RDS_USERNAME=shippable RDS_PASSWORD="" RDS_DB_NAME=test RDS_PORT=3306
    - secure: amafl3gqciiq4GajtjQkI9MXEgbMj6YU1bD4Q0h1yO4HNAZkP5/zUyuZ1kuEaOflOgbVXyu0zjF0SeHLTsJzsW0iKZ6u4r2scBiJxXe/f7U719YpOWhzmwUd6Mc8Apq8tvqEiCgB+fPD7FnFAVF20kpgwgzDRfEXkC5FsbLkUz3I5yjzXN91NIzRrMZCGnTvbqeVRoZGN0QvywygKKnwF/jlYidiHhmO6U5dZnOw/tJ5zVib2ueI4bDHm4uukqy23Qgjbj4bjHl6E7Mft+UOSBYOmT0dbJIKoz0ZbIb5Gx/lsjoQ6WDdNPA8icVmx0Ho7nM20BdvJBwxYPgxuwJmFQ==

before_install:
  - if [ $BRANCH == "develop" ]; then git remote -v | grep ^openshift || git remote add openshift $OPENSHIFT_REPO; fi
  - if [ ! -e $EB_TOOLS ]; then wget -q -O /tmp/eb.zip https://s3.amazonaws.com/elasticbeanstalk/cli/$EB_VERSION.zip && mkdir -p $EB_TOOLS_DIR && unzip /tmp/eb.zip -d $EB_TOOLS_DIR; fi

before_script:
  - if [ $BRANCH == "master" ]; then mkdir -p shippable/testresults; fi
  - if [ $BRANCH == "master" ]; then mkdir -p shippable/codecoverage; fi
  - mysql -e 'create database if not exists test;'
  - if [ $BRANCH == "master" ]; then mkdir -p ~/.elasticbeanstalk; fi
  - if [ $BRANCH == "master" ]; then echo 'AWSAccessKeyId=AKIAJ3YKCBOMIXO5JVDQ' >> ~/.elasticbeanstalk/aws_credential_file; fi
  - if [ $BRANCH == "master" ]; then echo 'AWSSecretKey='$AWSSecretKey >> ~/.elasticbeanstalk/aws_credential_file; fi

script:
  - if [ $BRANCH == "master" ]; then mkdir -p .elasticbeanstalk; fi
  - if [ $BRANCH == "master" ]; then cp bsconfig .elasticbeanstalk/config; fi

after_success:
  - if [ $BRANCH == "master" ]; then $EB_TOOLS/AWSDevTools/Linux/AWSDevTools-RepositorySetup.sh; fi
  - if [ $BRANCH == "master" ]; then export PATH=$PATH:$EB_TOOLS/eb/linux/python2.7/ && virtualenv ve && source ve/bin/activate && pip install boto==2.14.0 && eb push; fi
  - if [ $BRANCH == "develop" ]; then git push -f openshift $BRANCH:master; fi

  # include
branches:
  only:
    - develop
    - master`