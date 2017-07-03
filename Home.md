Welcome to the oneclick-oinic-lynx-ui wiki!<br>
#Initial setup 
This will help ensure a developer has all the NPM packages necessary to create a new project or start a new project.

## Install NodeJs 
Test if you already have NodeJs by running <br>
`node -v`<br>
At the time of writing you should have at least `v6.9.2`<br>
If that doesn't return a result [install NodeJS](https://nodejs.org/en/download/) <br>
If you NodeJs is out of date then run the following <br>
`npm cache clean -f` <br>
`sudo npm install -g n` <br>
If NPM is not installed follow the instructions below then update node and npm again to ensure you are on the latest version.

## Install Node Package Manager (NPM)
Test if you already have npm by running <br>
`npm -v`<br>
At the time of writing you should have at least `3.10.9`<br>
If npm is out of date or not installed run
`npm install npm -g`

## Install Apache Cordova
Test if you already have Cordova by running <br>
`cordova -v`<br>
At the time of writing you should have at least `6.4.0`<br>
If Cordova is out of date or not installed run <br>
`npm install -g cordova`

## Install Ionic
Test if you already have Ionic by running <br>
`ionic -v`<br>
At the time of writing you should have at least `2.1.18`<br>
If Ionic is out of date or not installed run <br>
`npm install -g ionic`

## Running the application
Run in the browser: <br>
`ionic serve`<br>

Quick run on an emulator with logged resulst to the console:<br>
`ionic emulate cordova [platform] -l -c` ios, android, 

Run on a device or simulator:<br>
`ionic cordova run ios`<br>
If that fails with an error "“Error: Cannot read property ‘replace’ of undefined”" try the following: <br>
`cd platforms/ios/cordova/`<br>
`npm install ios-sim` <br>
`cordova platform update ios-sim`

`ionic cordova run android`<br>
If that fails with an error "“Error: Cannot read property ‘replace’ of undefined”" try the following: <br>
`cd platforms/android/cordova/`<br>
`npm install android`<br>
`cordova platform update android`

To start a new ionic project the command should be <br>
`ionic start <APP NAME> --type=ionic-angular` <br>
From there you will have a variety of templates to use. This project is based on the side menu.


