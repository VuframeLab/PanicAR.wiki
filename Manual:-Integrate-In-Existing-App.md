This is a short guide aimed at helping you to integrate the PanicAR Framework in a new App. 

## Prerequisites

* PanicARLib.framework
* AR Assets folder

For the purpose of this tutorial we create a simple new App based on the Single-View App Template that comes with Xcode.

![Step 1](http://docs.dopanic.com/tutorials/step1a.png)

## 1. Adding the PanicAR Framework

The App is called NewPanicARApp – the Xcode Project is open. Now drag and drop the PanicARLib.framework from Finder to XCode (you may add it anywhere, but adding it to the Frameworks-Group is recommended).

![Step 1](http://docs.dopanic.com/tutorials/step1b.png)

## 2. Adding Required Frameworks / Dependencies

Go to the Build Targets Build Phases Tab and open the Link Binary with Librarys section:

![Step 1](http://docs.dopanic.com/tutorials/step2a.png)

No add the following frameworks:

* CoreLocation
* CoreMotion
* AVFoundation
* MapKit (you can change the type on this one to "Optional")

Make sure the UIKit, Foundation and CoreGraphics Frameworks are also added to the Project.

It should look like this:

![Step 1](http://docs.dopanic.com/tutorials/step2b.png)

## 3. Adding PanicAR Assets

Add the AR Assets folder by dragging it from Finder to XCode. The AR Assets include Default GFX, Marker Templates and 3D Meshs for Rendering.

## 4. Import Framework Header

