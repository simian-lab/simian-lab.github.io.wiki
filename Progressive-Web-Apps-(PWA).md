The [Progressive Web Apps](https://developers.google.com/web/progressive-web-apps/), also known by the abbreviation PWA, are a new way to deliver content to the users by getting together the best features from the web and the mobile apps.

Suggested video: [Progressive Web Apps: Great Experiences Everywhere (Google I/O '17)](https://youtu.be/m-sCdS0sQO8)

This is done with a very important file called "service worker". It is the core of each PWA where all the magic is defined and controlled. As you can see [here](https://caniuse.com/#feat=serviceworkers) it is not supported yet by Safari. But we think this is going to change anytime soon.

![Traditional vs PWA](https://speckyboy.com/wp-content/uploads/2016/10/progressive-web-applications-01.jpg)

So, you need to know how the service worker controls all the network requests from your app. You can read [this official documentation](https://developers.google.com/web/fundamentals/primers/service-workers/) from the Google's Web Fundamentals page. Once you have understood the life cycle of each service worker you are ready to begin. 

If you are going to start writing your service worker you maybe should take a look to [Workbox](https://developers.google.com/web/tools/workbox/). This is a collection of libraries and build tools that make it easy to store files locally and implement different caching strategies.

When you have finished you need to test your file in order to know if it is working as we want it. For this you should use [Lighthouse](https://github.com/GoogleChrome/lighthouse). This extension for Google Chrome tells you what are you doing wrong, what is missing and what is already ok. Use it and check which are the changes and improvements you can do in your service worker.

Both Workbox and Lighthouse are products build by Google, so we think they are the best and most updated options out there.