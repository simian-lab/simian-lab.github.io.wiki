This is a summary of the software we **require** you to use. We're pretty much cool with anything you want to install on your machine. However, we do need you to have all the things listed below.

## Browsers and tools
* [Chrome](https://www.google.com/intl/en/chrome/browser/), with [PostMan](https://chrome.google.com/webstore/detail/postman-rest-client/fdmmgilgnpjigdojojpjoooidkmcomcm?hl=en) and [JSONView](https://chrome.google.com/webstore/detail/jsonview/chklaanhfefbnpoihckbnefhakgolnmc?hl=en)
* [Chrome Canary](https://www.google.com/intl/en/chrome/browser/canary.html)
* [Firefox](https://www.mozilla.org/en-US/firefox)
* [Firefox nightly](http://nightly.mozilla.org/)
* [Opera](http://www.opera.com/), with [Mobile Emulator](http://www.opera.com/developer/mobile-emulator)

## Coding Applications
* Code editor: Any editor will do, as long as it supports [editorconfig](http://editorconfig.org/#download) (and [emmet](http://emmet.io/download/) doesn't hurt). [[SublimeText]] is one of our favourites, as well as [[vim]].
* [editorconfig](http://editorconfig.org/#download): duh.
* git client: This could be the [git terminal command](https://www.kernel.org/pub/software/scm/git/docs/) or a visual client; we recommend [SourceTree](http://www.sourcetreeapp.com/).

## Development environment
* [[Vagrant]]
* [VirtualBox](https://www.virtualbox.org/)

## Ubuntu Quick start
* You should get all the upgrades from ubuntu to start, you can do with `sudo apt-get update` + `sudo apt-get upgrade`, it's necessary restart the computer until the console say "0 updates", do this before install anything else, to open the console use Ctrl+Alt+T
* After updates, install Chrome from the link [above](#browsers-and-tools) executing .deb file downloaded
* Use the follow commands and instructions to install all you need, the `code` should be inserted in the console in the same order they appear
1. Install Oracle Java
  - If you’ve already installed OpenJDK in Ubuntu Software Center. Remove it by running this command `sudo apt-get purge openjdk*`
  - To add the ppa, run `sudo add-apt-repository ppa:webupd8team/java`
  - `sudo apt-get update`
  - To install `sudo apt-get install oracle-java8-installer`
  - If you want install another version use `sudo apt-get install oracle-java9-installer`
2. SmartGit
  - `sudo add-apt-repository ppa:eugenesan/ppa`
  - `sudo apt-get update`
  - `sudo apt-get install smartgit`
  - Optional `sudo apt-get install smartgithg`
  - SmartGit aplication should appear in the linux menu
3. Desktop Slack
  - [Download and Install](https://slack.com/downloads)
4. VirtualBox and Vagrant
  - Install VB from the .deb file downloaded in [this](https://www.virtualbox.org/wiki/Linux_Downloads) page
  - Download Vagrant from [this](https://www.vagrantup.com/downloads.html) page, download the .deb file
  - To avoid troubles, make sure you already have this configuration in your BIOS setup  
You could find it by  "Virtualization Technology"  
![](http://escueladigital.pe/sites/__escueladigital/files/styles/large/public/imagenes/posts/capa-0.jpg?itok=9JChlLHC)
  - `vagrant box add precise64 https://cloud-images.ubuntu.com/vagrant/trusty/current/trusty-server-cloudimg-amd64-vagrant-disk1.box`
  - `vagrant box add saucy64 https://cloud-images.ubuntu.com/vagrant/trusty/current/trusty-server-cloudimg-amd64-vagrant-disk1.box`
5. Node and Ionic
  - `sudo apt-get update`
  - `sudo apt-get upgrade`
  - `sudo apt-get install npm`
  - Follow [this](https://docs.npmjs.com/getting-started/fixing-npm-permissions) guide
  - Update node: `npm install -g npm`
  - `sudo npm cache clean -f`
  - `sudo npm install -g n`
  - `sudo n stable`
  - `npm install -g cordova ionic bower`
  - Use this to fix permmision errors in Bower:`sudo ln -s /usr/bin/nodejs /usr/bin/node`
  - Fix ENOSPC `echo fs.inotify.max_user_watches=524288 | sudo tee -a /etc/sysctl.conf && sudo sysctl -p`
  - Sometimes you need the latest version of node, this will help you whit that
  - `sudo npm cache clean -f`
  - `sudo npm install -g n`
  - `sudo n stable`
  - `sudo ln -sf /usr/local/n/versions/node/<VERSION>/bin/node /usr/bin/node`
  - if you got troubles between sudo and user versions you can clear it by `sudo apt-get purge nodejs`
`sudo apt-get autoremove`
6. Sublime
  - Download the .deb file from [this](http://www.sublimetext.com/3) page and install
7. Chrome addons (you need to open this links from chrome)
  - [Toggl](https://chrome.google.com/webstore/detail/toggl-button/oejgccbfbmkkpaidnkphaiaecficdnfn?hl=es-419)
  - [Dev Editor](https://chrome.google.com/webstore/detail/chrome-dev-editor-develop/pnoffddplpippgcfjdhbmhkofpnaalpg)
  - [Hangouts](https://chrome.google.com/webstore/detail/hangouts/knipolnnllmklapflnccelgolnpehhpl)
  - [JSON Formatter](https://chrome.google.com/webstore/detail/json-formatter/bcjindcccaagfpapjjmafapmmgkkhgoa)
  - [Sunrise Calendar](https://chrome.google.com/webstore/detail/sunrise-calendar/mojepfklcankkmikonjlnidiooanmpbb)
  - [Postman](https://chrome.google.com/webstore/detail/postman-rest-client/fdmmgilgnpjigdojojpjoooidkmcomcm)