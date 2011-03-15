# Demo-Project: PanicAR Demo

 ### Adding the PanicAR Framework
Drag and Drop the PanicARLib.framework (or PanicARLib_Demo.framework) from Finder to XCode (you may add it anywhere, but adding it to the Frameworks-Group is recommended).

 ### Required Frameworks
Add the CoreLocation, OpenGLES, and QuartzCore Frameworks. Make sure the UIKit, Foundation and CoreGraphics Frameworks are also added to the Project.

 ### Adding ARController.xib
There is a template of a fully setup ARController interface file. To get things going fast, just drag the file from Finder to Xcode. This file may not be renamed, the AR Controller will always be initialized from the ARController.xib.

 ### Adding PanicAR Assets
Add the AR Assets folder by dragging it from Finder to XCode. The AR Assets include Default GFX, Marker Templates and 3D Meshs for Rendering.

### Support C-Code Parts of the Framework (important)
For performance reasons parts of the framework are written in C. In order to allow for correct compilation of mixed-code sources, all Objective-C-Source-Files which access methods of the AR Framework must be renamed to the extension .mm (e.g. MyAppDelegate.m -> MyAppDelegate.mm).

### Configuring Project and/or Build Target
Make sure to setup the following Parameters either in the XCode Project Settings or the configuration of the Build Target for your app: