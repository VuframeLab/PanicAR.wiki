# Troubleshooting

This comprehensive database of known pitfalls will help you get your App up and running with PanicAR.

## Compiling and Code Issues

### 1. Build Warning about un-assigned fields in Interface Builder Files
Open and re-save any XIB files included in PanicAR.

### 2. Build errors, e.g. "\<Cstddef\> no such file or directory" or "Expected ..."
1. Make sure the framework is correctly included and found during the build process, if necessary add the Framework path to "Framework Search Paths" in either project settings or build target settings (make sure build target does not overwrite project settings)
2. Force XCode to look for the Framework in the Paths you set forth by setting "Always Search User Paths" to "YES".
3. Use recursive paths!
4. Don't forget to set the "Other Linker Flags" to include "-ObjC"
5. Make sure any file including (recursively) the PanicARLib has a .mm extension, only then will the compiler link to the C code parts of the PanicARLib.

### 3. -[YourAppDelegate arDidChangeOrientation:radarOrientation:]: unrecognized selector sent to instance XY
You forgot to implement the ARControllerDelegate in your App Delegate


### 4. +[ARController validateAPIKey:]: unrecognized selector sent to class
Checkout the latest version of the Framework! This is a bug that was fixed in 1.03b

### 5. Random Selectors not recognized at runtime
Add "-ObjC" to "Other Linker Flags" in Build Settings.
cf. http://developer.apple.com/library/mac/#qa/qa1490/

### 6. MobileCoreServices.framework not found

Symptom:

`Undefined symbols for architecture armv6:
  "_kUTTypeImage", referenced from:
      -[ARController initWithNibName:bundle:] in PanicARLib(ARController.o)
  "_kUTTypeMovie", referenced from:
      -[ARController initWithNibName:bundle:] in PanicARLib(ARController.o)`

Solution:

Add the MobileCoreServices Framework

### 7. OBJ Files not loading or not rendered correctly

PanicAR needs OBJ files with a single object per file, the polygons of the object need to be triangulated, PanicAR supports only one UV map per object.