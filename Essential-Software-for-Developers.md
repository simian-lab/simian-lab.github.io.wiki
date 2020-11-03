This is a summary of the software we **require** you to use. We're pretty much cool with anything you want to install on your machine. However, we do need you to have all the things listed below.

## Browsers and Tools
The most common browsers, we recommend this browsers for you to work happily:
 > * [Chrome](https://www.google.com/intl/en/chrome/browser/) (this browser is the most used of our team).
 > * [Firefox](https://www.mozilla.org/en-US/firefox).

Chrome addons (you need to open this links from chrome)
  > - [Toggl](https://chrome.google.com/webstore/detail/toggl-button/oejgccbfbmkkpaidnkphaiaecficdnfn?hl=es-419)
  > - [AMP Validator](https://chrome.google.com/webstore/detail/amp-validator/nmoffdblmcmgeicmolmhobpoocbbmknc?hl=es-419).
  > - [META SEO Inspector] (https://chrome.google.com/webstore/detail/meta-seo-inspector/ibkclpciafdglkjkcibmohobjkcfkaef?hl=es-419)
  > - [JSON Formatter](https://chrome.google.com/webstore/detail/json-formatter/bcjindcccaagfpapjjmafapmmgkkhgoa)
  > - 

***
## Needed Applications
 >* [Slack](https://slack.com/intl/es-co/downloads/linux) (also you can use it from your browser).
 >* [Postmant Client](https://www.postman.com/downloads/)
***
## Coding Applications
 >* Code editor: Any editor will work, as long as it supports [editorconfig](http://editorconfig.org/#download) (and [emmet](http://emmet.io/download/) doesn't hurt). [[SublimeText]] is one of our favourites, as well as [[vim]] and others as: [VisualStudio Code](https://code.visualstudio.com/download) and [PhpStorm](https://www.jetbrains.com/es-es/phpstorm/download/) (if you have student email you can use it with academic license).
 >* git client: This could be the [git terminal command](https://www.kernel.org/pub/software/scm/git/docs/) or a visual client; we recommend [Sublime Merge](https://www.sublimemerge.com/download) or [SourceTree](http://www.sourcetreeapp.com/).
***
## Recommended plugins for code editors
 >* [editorconfig](http://editorconfig.org/#download): duh.
 >* [emmet](http://emmet.io/download/).
 >*
***
## Development environment
 >* Docker.
 >* Node (use [NVM](https://github.com/nvm-sh/nvm), it's cool)
***
## Ubuntu Quick Start (for real Simians!)
You should get all the upgrades from ubuntu to start, you can do with `sudo apt-get update` + `sudo apt-get upgrade`, it's necessary restart the computer until the console say "0 updates", do this before install anything else.
After updates, install Chrome from the link [above](#browsers-and-tools) executing .deb file downloaded.
Use the follow commands and instructions to install all you need, the `code` should be inserted in the console in the same order they appear.
1. Install Oracle Java
  >- If you’ve already installed OpenJDK in Ubuntu Software Center. Remove it by running this command `sudo apt-get purge openjdk*`
  >- To add the ppa, run `sudo add-apt-repository ppa:webupd8team/java`
  >- `sudo apt-get update`
  >- To install `sudo apt install default-jdk`, after `sudo apt-get install oracle-java8-installer` (
  >- If you want install another version use `sudo apt-get install oracle-java9-installer`
2. Sublime Merge
  >- `sudo add-apt-repository ppa:eugenesan/ppa`
  >- `sudo apt-get update`
  >- `sudo apt-get install smartgit`
  >- Optional `sudo apt-get install smartgithg`
  >- SmartGit aplication should appear in the linux menu
3. Desktop Slack
  >- [Download and Install](https://slack.com/downloads)
5. Node and Ionic
  >- `sudo apt-get update`
  >- `sudo apt-get upgrade`
  >- `sudo apt-get install npm`
  >- Follow [this](https://docs.npmjs.com/getting-started/fixing-npm-permissions) guide
  >- Update node: `npm install -g npm`
  >- `sudo npm cache clean -f`
  >- `sudo npm install -g n`
  >- `sudo n stable`
  >- `npm install -g cordova ionic bower`
  >- Use this to fix permmision errors in Bower:`sudo ln -s /usr/bin/nodejs /usr/bin/node`
  >- Fix ENOSPC `echo fs.inotify.max_user_watches=524288 | sudo tee -a /etc/sysctl.conf && sudo sysctl -p`
  >- Sometimes you need the latest version of node, this will help you whit that
  >- `sudo npm cache clean -f`
  >- `sudo npm install -g n`
  >- `sudo n stable`
  >- `sudo ln -sf /usr/local/n/versions/node/<VERSION>/bin/node /usr/bin/node`
  >- if you got troubles between sudo and user versions you can clear it by `sudo apt-get purge nodejs`
`sudo apt-get autoremove`
6. Docker
7. Sublime
  >- Download the .deb file from [this](http://www.sublimetext.com/3) page and install
8. NVM
9. Postman
