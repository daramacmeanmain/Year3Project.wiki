# System Requirements
This application should run on most modern smart phone devices and operating systems. However for the purposes of the project I've only tested it on Android. The app can also run in a web browser by typing `ionic serve` into the command line in the project folder.

As the app has not yet been made publicly available on the Google Play store, Ionic must be installed in order to run it in-browser.  
In order for Ionic to be installed, however, both [Node.js](https://nodejs.org/en/) and subsequently, using an `npm` command provided by Node.js, Cordova must be installed on your computer.  
From there Ionic can be installed, also using the `npm` command. This is also required to export the app to a smart phone device, or for running the app in the browser. Exporting the app to an Android device is done using the command `ionic run android` in the command line of the project folder. However in order for your Android device to be detectable by Ionic, it must have USB debugging enabled. More information on how to install and set up the necessary components can be found in the README of this project.

Finally, an active internet connection is required to use the features of the app as the database is located on a remote server.