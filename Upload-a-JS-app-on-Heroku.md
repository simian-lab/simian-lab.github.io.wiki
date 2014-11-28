# Create the app on Heroku

Create a Heroku app its pretty simple. Just log in your Heroku account and click the `+` icon on the right top of the screen. There, write the app name and click `Create App`.

# Create Procfile and web.js
In order to use your app, you'll need to set a node.js server and instruct Heroku to run it. First create a `Procfile` with only this line

`web: node web.js`

Now, create a `web.js`. That will be your node.js sever. If you need to implement anything on the server that serves your app, you should change this file. This is a basic example:

```JS
var express = require('express');
var app = express();

app.use('/', express.static(__dirname + '/public'));

app.listen(process.env.PORT || 5000);
```

If you want to test your local node.js server, head on the app folder on console and run `foreman start web`