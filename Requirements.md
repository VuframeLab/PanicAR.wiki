### Recommended Deployment Target
iOS 4.x (the Demo project is designed to run on iOS 4.x)

### Minimum Deployment Target
* 3.1.3 on iPhone
* 3.2 on iPad
* the Framework will automatically fallback to lesser functionality on non-supported devices

### iOS 3.x Restrictions
* there are various API calls not supported on pre-iOS-4.0 devices
* these API calls are caught by the framework so the App won't crash on pre-iOS-4.0 devices
* as a consequence some framework calls won't work on pre-iOS-4.0 devices
* here is a quick overview of those methods not supported on pre-iOS-4.0 devices (cf. the documentation of those methods for more details and work arounds)
** ARController - locationServicesAvailable – will always return YES
** ARController - deviceSupportsAR – will always return YES