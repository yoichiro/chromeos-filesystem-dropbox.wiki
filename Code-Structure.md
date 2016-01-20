Code Structure

This document describes you code structure of this software. Mainly, I write down about the directory structure and the purpose of each file.

# Directories

* [/](https://github.com/yoichiro/chromeos-filesystem-dropbox) - Build files, Configuration files, and etc.
* [/app](https://github.com/yoichiro/chromeos-filesystem-dropbox/tree/master/app) - This directory has one HTML file and the manifest.json file.
* [/app/_locales/en](https://github.com/yoichiro/chromeos-filesystem-dropbox/tree/master/app/_locales/en) - There is one message resource file for English.
* [/app/icons](https://github.com/yoichiro/chromeos-filesystem-dropbox/tree/master/app/icons) - This directory has some image files.
* [/app/scripts](https://github.com/yoichiro/chromeos-filesystem-dropbox/tree/master/app/scripts) - There are some JavaScript files.
* [/app/styles](https://github.com/yoichiro/chromeos-filesystem-dropbox/tree/master/app/styles) - There is one css stylesheet definition file.
* [/test](https://github.com/yoichiro/chromeos-filesystem-dropbox/tree/master/test) - Currently, all files are garbages...
* [/docs](https://github.com/yoichiro/chromeos-filesystem-dropbox/tree/master/docs) - Currently, there is one image file which is referenced by the README.md file.

At least, if you are programmer, first you should enter the /app/scripts directory and see each JavaScript files to understand this app's behaviors.

# Files

## For Building

### [/Gruntfile.js](https://github.com/yoichiro/chromeos-filesystem-dropbox/blob/master/Gruntfile.js)

This file defines all procedures to build this software with [grunt](http://gruntjs.com/).

### /package.json

The building procedures are using many sub tasks for the grunt. This file defines the used sub tasks.

### /bower.js

This software is using [bower](http://bower.io/) to manage packages. This software is using [Polymer 0.5](https://www.polymer-project.org/0.5/), and this file defines each polymer components as depended packages.

### /.jshintrc

[JSHint](http://jshint.com/) is a software to check the Javascript Code as a static code analzing. This file defines each check rule. That is, this file has many flags to turn on/off each checking process. JSHint is executed by the grunt tool automatically, because the Gruntfile.js has the task to execute the JSHint.

## HTML

### /app/window.html

This is a HTML file for the screen which users see at first when this software is launched. For instance, this HTML file has one button to start mounting the Dropbox storage. The click event is handled by the function defined in the /app/scripts/window.js file. This HTML elements consists of Polymer components.

## JavaScript



## Other

### /app/manifest.json

This is a manifest file which is needed for Chrome Apps.
