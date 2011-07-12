## Loading Templates resolution-dependently

For technical reasons PanicAR does not support automatic loading of resolution-dependent assets (with '@2' notation in file names).
In case you want to load a resolution-dependent asset you have to do so manually for now.
Here is a code snippet to show you how:

```objective-c
	contentScale = [UIScreen mainScreen].scale; // 4.x API call
	BOOL needsHighRes = (contentScale > 1.0);
	ARMarkerTemplate* myTemplate = [ARMarkerTemplate loadMarkerTemplate:(needsHighRes ? @"ImageMarker_2x" : @"ImageMarker") aspect:0.5];
```