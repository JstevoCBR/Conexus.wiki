## Development Environment
You need to have Maven Repository set up, grab the settings.xml file from here: http://diacnexus/software/

More info here Maven BUT note you should use Maven 3.2.2 for mobile development.
Setting up Netbeans is discussed here: Netbeans tips and tricks

## Hybrid Mobile Apps
**Structure**
Hybrid mobile apps are:

* Small
* Single page web apps wrapped in a native wrapper.
* SHOULD LOOK NATIVE (Dojo provides this for free)!
*  should look like native iOS app on iPhone
*  should look like native android app on android
* should look like native WP8 app on Windows Phone
Should not look like iPhone app on every platform!

**Setting up your Project**
The DIBP Maven Repository contains a Maven Archetype which will build a bare-bones Mobile project for you.
You will need the latest archetype version number found here: http://diacnexus:8080/nexus/index.html#nexus-search;quick~mobile_app_archetype
The archetype saves you a lot of work, it: fetches Dojo, sets up a custom Dojo build, bundles Jetty web server, builds your Splash/Icon images...


