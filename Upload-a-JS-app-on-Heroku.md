# Create the app on Heroku

Creating a Heroku frontend app its pretty simple. Just log in your Heroku account and click the `+` icon on the right top of the screen. There, write the app name and click `Create App`.

# Create Procfile and web.js
In order to use your app, you'll need to set a node.js server and instruct Heroku to run it. First create a `Procfile` on the project's root with this line:

`web: node web.js`

Now, create a `web.js` under the project's root folder. That will be your node.js sever. If you need to implement anything on the server that serves your app, you should change this file. This is a basic example:

```JS
var express = require('express');
var app = express();

app.use('/', express.static(__dirname + '/public'));

app.listen(process.env.PORT || 5000);
```

If you want to test your local node.js server, head on the app folder on console and run `node web.js`. Keep in mind that you'll have to restart the server each time you make a change; if you want it to reload automatically, use `foreman web.js`. You'll need to install foreman (`npm install -g foreman`) in order for this to work.

#Buildpacks

On Heroku: under settings, go to `Config Vars` aand add one with key `BUILDPACK_URL` and value `http://hello.heroku.com/e/36622/oku-heroku-buildpack-multi-git/2rc718/432682833`

On your code: add a `.buildpacks` file on the root that contains the lines of all buildpacks you'll use. For example, add these:

```
https://github.com/heroku/heroku-buildpack-nodejs
https://github.com/ejholmes/heroku-buildpack-bower
```

# Configuring the deployment process

Now you have to configure Shippable.

- First, go to [Shippable](https://app.shippable.com/) and then go to `github/simian-lab` or `bitbucket/simian`, depending on where your repo is.
- Click on `Sync Repos` and then on `Repos`. Search the name of your repo and click `Enable`.
- Create a `shippable.yml` file like this (Remember to replace `YOUR_APP_NAME` app name from your heroku app:

```
language: node_js

node_js:
 - 0.10.31

env:
  global:
    - APP_NAME=YOUR_APP_NAME

script:
  - mocha

after_success:
  - git push -f git@heroku.com:$APP_NAME.git $BRANCH:master

# include
branches:
  only:
    - develop
```
- Add a test.js file like this one (for now it makes a always true test):
```JS
var assert = require("assert")
describe('Array', function(){
  describe('#indexOf()', function(){
    it('should return -1 when the value is not present', function(){
      assert.equal(-1, [1,2,3].indexOf(5));
      assert.equal(-1, [1,2,3].indexOf(0));
    })
  })
})

```

- Push your changes to your remote Github/Bitbucket repo, and check your build on [Shippable](https://app.shippable.com/).

- Finally, test your app using the heroku URL of the app (or the alias if already configured)