# Ionic #

Well, it seems you want to start working with Ionic. Maybe you want to know that we already used it for projects like [[EventCenter|http://eventcenter.co]] and the Bancóldex Challenge.

First of all is important you follow the getting started steps described [[here|http://ionicframework.com/getting-started/]]. But nothing is perfect, and you may have problems running the build of Android and iOS. So we have documented here some solutions that helped us with the problems that arose while we worked with this framework.

At first you may not be able to build the Android app if you don´t have installed the SDK. So, if you are on a Mac you can install easily the Android SDK with [[Brew|http://brew.sh/]] running: `brew install android-sdk`. If you are working on Linux or Windows and are having this same issue you can read [[this|https://developer.android.com/sdk/installing/index.html]].

Also, when you are running `ionic platform add android` you could have the following error:

`Error: ANDROID_HOME is not set and "android" command not in your PATH.`

To fix this you need to edit your `.bash_profile` (`vi ~/.bash_profile`) and add the following lines for Mac OS X. If you are using other OS please check [[this|http://stackoverflow.com/questions/26356359/error-android-home-is-not-set-and-android-command-not-in-your-path-you-must-ful]].

`export ANDROID_HOME=/<installation location>/android-sdk`

`export PATH=${PATH}:$ANDROID_HOME/tools:$ANDROID_HOME/platform-tools`

You need to be sure of the `android-sdk` location. Also you may have problems with Java, check if you have installed the JRE and the JDE. Then, if you are still having problems maybe you need to add the `JAVA_HOME` variable on your `.bash_profile`. 

Finally my `.bash_profile` is like this:

`export ANDROID_HOME=/usr/local/Cellar/android-sdk/23.0.2`

`export JAVA_HOME=/usr/libexec/java_home -v 1.8`

`export PATH=${PATH}:$ANDROID_HOME/tools:$ANDROID_HOME/platform-tools`

Don't forget to refresh the bash file with `source ~/.bash_profile`

If your Android emulator doesn't work if multiple ABI's are installed [[this|https://issues.jenkins-ci.org/browse/JENKINS-13906?page=com.atlassian.jira.plugin.system.issuetabpanels:changehistory-tabpanel]] might help. Also be sure to read the [[Android documentation|http://developer.android.com/tools/devices/managing-avds-cmdline.html]] for managing the Android Virtual Devices (AVD).

Also, if at some point you have the following error:

`Error: Please install Android target 19 (the Android newest SDK). Make sure you have the latest Android tools installed as well. Run "android" from your command-line to install/update any missing SDKs or tools.`

Enter command `android`, it should enter the Android SDK manager, check if Android SDK build-tools inside tools has the 19 revision checked, also check inside Android directory of SDK platform api 19 is checked. Then install them.

As we are working with native applications we need to use some plugins in order to use the phone's hardware. For that we use [[ngCordova|http://ngcordova.com/]]. This has several plugins to use the different features of the phone. You can learn how install it and use it on the [[official documentation|http://ngcordova.com/docs/]].

Sometimes the android package manager fails to download the packages, it says `Read timeOut`. Simply try with a different network, or connect directly with cable to the router. Remember to set the target on `project.properties` to the version you have downloaded


## Build en IOS

IOS is a bit more annoying than android, but it can be done with patience. To build the app for IOS, you'll need a MAC, and a lot of certificates. Use [[this|http://www.raywenderlich.com/8003/how-to-submit-your-app-to-apple-from-no-account-to-app-store-part-1]] guide to help you to upload it to Itunes Connect, to test it on TestFlight. To upload it, also [[this video|https://www.youtube.com/watch?v=kggtfVoQwIo]] may help.

If you hit an error `Semantic Issue 'atomic' attribute on property 'statusCode' does not match the property inherited from 'NSHTTPURLResponse'`, check [[this|http://www.saintsatplay.com/blog/2014/09/xcode-6-semantic-issue-with-property-statuscode-inherited-from-nshttpurlresponse#.Vb_zo3Wlyko]]


## Push Notifications
For the notifications we used the Push Notification plugin from ngCordova. But it's important you read the [[Google Cloud Messaging (GCM)|http://developer.android.com/google/gcm/gs.html]] documentation and the [[Apple Push Notification (APN)|http://www.raywenderlich.com/32960/apple-push-notification-services-in-ios-6-tutorial-part-1]] tutorial.

## On iOS 10 the permissions of execution has changed, in the `<meta>` of `Content-Security-Policy` place:
`<meta http-equiv="Content-Security-Policy"
      content="
      default-src gap://ready
                  file://*
                  *
                  ;
      script-src  'self'
                  data:
                  *
                  'unsafe-eval'
                  'unsafe-inline'
                  ;
      object-src  *
                  ;
      style-src   'self'
                  data:
                  127.0.0.1:*
                  http://*.gstatic.com
                  http://*.googleapis.com
                  https://*.gstatic.com
                  https://*.googleapis.com
                  'unsafe-inline'
                  ;
      img-src     'self'
                  data:
                  *
                  ;
      media-src   'self'
                  data:
                  ;
      font-src    'self'
                  data:
                  ;
      connect-src *
                  ;
      frame-src   gap://ready
                  ;
      child-src   *
                  gap://ready
      ">`