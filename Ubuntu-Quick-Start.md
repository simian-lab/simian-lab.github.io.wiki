## Install essential software on Ubuntu (the OS for real Simians!).
You should get all the upgrades from ubuntu to start, you can do with `sudo apt-get update` + `sudo apt-get upgrade`, it's necessary restart the computer until the console say "0 updates", do this before install anything else.
After updates, install Chrome from the link [above](#browsers-and-tools) executing .deb file downloaded.
Use the follow commands and instructions to install all you need, the `code` should be inserted in the console in the same order they appear.
1. Install Oracle Java
  > - If you’ve already installed OpenJDK in Ubuntu Software Center. Remove it by running this command `sudo apt-get purge openjdk`.
  > - To add the ppa, run `sudo add-apt-repository ppa:webupd8team/java`.
  > - `sudo apt-get update`.
  > - To install `sudo apt-get install oracle-java8-installer` (this is the latest LTS version).
  > - If you want install another version use `sudo apt-get install oracle-java9-installer`.
2. Sublime Merge
  > - Install the GPG key `wget -qO - https://download.sublimetext.com/sublimehq-pub.gpg | sudo apt-key add -`.
  > - Ensure apt is set up to work with https sources `sudo apt-get install apt-transport-https`.
  > - Select the channel to use `echo "deb https://download.sublimetext.com/ apt/stable/" | sudo tee /etc/apt/sources.list.d/sublime-text.list`.
  > - Finally execute `sudo apt-get update` and `sudo apt-get install sublime-merge`.
3. Desktop Slack
  > - [Download and Install](https://slack.com/downloads) (also you can use it from browser, relax).
5. Node and Ionic
  > - `sudo apt-get update`.
  > - `sudo apt-get upgrade`.
  > - `sudo apt-get install npm`.
  > - Follow [this](https://docs.npmjs.com/getting-started/fixing-npm-permissions) guide.
  > - Update node: `npm install -g npm`.
  > - `sudo npm cache clean -f`.
  > - `sudo npm install -g n`.
  > - `sudo n stable`.
  > - `npm install -g cordova ionic bower`.
  > - Use this to fix permission errors in Bower:`sudo ln -s /usr/bin/nodejs /usr/bin/node`.
  > - Fix ENOSPC `echo fs.inotify.max_user_watches=524288 | sudo tee -a /etc/sysctl.conf && sudo sysctl -p`.
  > - Sometimes you need the latest version of node, this will help you with that.
  > - `sudo npm cache clean -f`.
  > - `sudo npm install -g n`.
  > - `sudo n stable`.
  > - `sudo ln -sf /usr/local/n/versions/node/<VERSION>/bin/node /usr/bin/node`.
  > - if you got troubles between sudo and user versions you can clear it by `sudo apt-get purge nodejs`.
`sudo apt-get autoremove`.
6. Docker Engine
  > - First uninstall old versions `sudo apt-get remove docker docker-engine docker.io containerd runc`.
  > - Update the apt package `sudo apt-get update` and `sudo apt-get install \
    apt-transport-https \
    ca-certificates \
    curl \
    gnupg-agent \
    software-properties-common`.
  > - Add Docker’s official GPG key `curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`.
  > - Use the following command to set up the stable repository `sudo add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
   $(lsb_release -cs) \
   stable"`.
  > - Install Docker Engine `sudo apt-get update` and `sudo apt-get install docker-ce docker-ce-cli containerd.io`.
  > - Verify that Docker Engine is installed correctly by running the hello-world image `sudo docker run hello-world`(For more information you can visit the official page [here](https://docs.docker.com/engine/install/ubuntu/)).
7. Docker Compose
  > - Run this command to download the current stable release of Docker Compose `sudo curl -L "https://github.com/docker/compose/releases/download/1.27.4/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose`.
  > - Apply executable permissions to the binary `sudo chmod +x /usr/local/bin/docker-compose`.
  > - Do test installation with `docker-compose --version` (For more information visit the official page [here](https://docs.docker.com/compose/install/)).
8. Sublime
  > - Download the .deb file from [this](http://www.sublimetext.com/3) page and install.
8. NVM
  > - Execute the follow command `curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.36.0/install.sh | bash`
  > - Test the installation with `nvm version` (For more information visit the page of [NVM](https://github.com/nvm-sh/nvm) on GitHub).
9. Postman
  > - Visit this [page](https://www.postman.com/downloads/), download and install.
***