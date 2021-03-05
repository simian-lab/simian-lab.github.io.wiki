# Generate things
* [[Favic-O-Matic | http://www.favicomatic.com/]]: the ultimate favicon generator.
* [[Favicon Generator | https://realfavicongenerator.net/]]
* [[GenerateWP | http://generatewp.com/]]: generate wordpress queries, register_post_type and more.
* [[Webfont Generator | http://www.fontsquirrel.com/tools/webfont-generator]]
* [Fonts Converter](https://everythingfonts.com/otf-to-svg)
* [Basic regex generator](https://txt2re.com/)

# Transform things
* [Convert CSV to SQL](http://www.convertcsv.com/csv-to-sql.htm)
* [Unix time converter](https://espanol.epochconverter.com/)

# Development
* [Wordpress Hooks List](http://hookr.io/)
* [Virtual Android Testing](https://www.genymotion.com/)

# Design
* [[Animate.css|https://daneden.github.io/animate.css/]]: A lot of CSS animations.
* [[cssreference.io|http://cssreference.io/]]: A free visual guide to CSS.
* [[Hamburguers|https://jonsuh.com/hamburgers/]]: Tasty CSS-animated hamburgers
* [[Hover.css|http://ianlunn.github.io/Hover/]]: A collection of CSS3 powered hover effects to be applied to links, buttons, logos, SVG, featured images and so on.
* [[Material Design Icons|https://design.google.com/icons/]]: Material icons are beautifully crafted, delightful, and easy to use in your web, Android, and iOS projects.
* [[Flat Preloaders|https://pixelbuddha.net/freebie/flat-preloaders]]
* [[boxShadows|https://boxshadows.com/]]: CSS box-shadow editor and quick presets.

# Optimize things
* [[TinyPNG | https://tinypng.com/]]: Advanced lossy compression for PNG images that preserves full alpha transparency.

# Search Engine Optimization
* [[Open Graph Object Debugger | https://developers.facebook.com/tools/debug/]]: you need to login on your Facebook account first.
* [[Twitter Card Validator | https://cards-dev.twitter.com/validator]]: you need to login on your Twitter account first.

# Performance
* [[WebPageTest | http://www.webpagetest.org/]]: Very useful tests for your page performance. Highly recommended, all the top pros use it.
* [[PageSpeed Insights | https://developers.google.com/speed/pagespeed/insights/]]: make your web pages fast on all devices.
* [[Pingdom Website Speed Test | http://tools.pingdom.com/fpt/]]: enter a URL to test the load time of that page, analyze it and find bottlenecks.
* [[Test My Site | https://testmysite.thinkwithgoogle.com/]]: Find out how well your site works across mobile and desktop devices.
* [[Yellow Lab Tools | http://yellowlab.tools/]]: Online test to help speeding up heavy web pages.
* [[The AMP Validator | https://validator.ampproject.org/]]
* [[GTmetrix | https://gtmetrix.com/]]

# Testing
* [[Google Design: Resizer | http://design.google.com/resizer/]]: Test your site on different sizes.
* [[Mobile-Friendly Test | https://www.google.com/webmasters/tools/mobile-friendly/]]: this test will analyze a URL and report if the page has a mobile-friendly design.
* [[Net-Renderer | http://netrenderer.com/]]: Online IE tester
* [Htaccess tester](https://htaccess.madewithlove.be/): Test htaccess to see if your Rewrite rules are working.

# Screen Recorder and gifs for ubuntu
* First install this: `sudo apt-get install imagemagick mplayer gtk-recordmydesktop`
* Then use ***Desktop Recorder*** to capture a portion of the screen/application to use as the screencast. After the Desktop Recorder has saved the recording into an ***OGV video***, ***MPlayer*** will be used to capture JPEG screenshots, saving them into the 'output' directory.
* On a terminal: `mplayer -ao null <video file name> -vo jpeg:outdir=output`
* Use _**ImageMagick**_ to convert the screenshots into an animated gifs: `convert output/* output.gif`
* OPTIONAL you can optimize the screenshots this way: `convert output.gif -fuzz 10% -layers Optimize optimised.gif`