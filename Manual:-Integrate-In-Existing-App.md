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

Add the following frameworks:

* CoreLocation
* CoreMotion
* AVFoundation

![Step 1](http://docs.dopanic.com/tutorials/step2a.png)

Make sure the UIKit, Foundation and CoreGraphics Frameworks are also added to the Project.

### Adding ARController.xib
There is a template of a fully setup ARController interface file. To get things going fast, just drag the file from Finder to Xcode. This file may not be renamed, the AR Controller will always be initialized from the ARController.xib.

### Adding PanicAR Assets
Add the AR Assets folder by dragging it from Finder to XCode. The AR Assets include Default GFX, Marker Templates and 3D Meshs for Rendering.

### Support C-Code Parts of the Framework (important)
For performance reasons parts of the framework are written in C. In order to allow for correct compilation of mixed-code sources, all Objective-C-Source-Files which access methods of the AR Framework must be renamed to the extension .mm (e.g. MyAppDelegate.m -> MyAppDelegate.mm).

### Configuring Project and/or Build Target
Make sure to setup the following Parameters either in the XCode Project Settings or the configuration of the Build Target for your app:

#### Other Linker Flags

**-ObjC**

_make sure Framework is correctly linked_

#### Always Search User Paths

**Yes**

_search for stuff in folders specified by you_

#### Framework Search Paths
**"$(SRCROOT)"/****

_folder to look for additional Frameworks (i.e. pAR)

make sure to enable the recursive option (/**)_


#### Other C Flags

**-DDEBUG**

_use this flag to globally enable the debug mode of the PanicAR Framework (which will generate additional console output)_