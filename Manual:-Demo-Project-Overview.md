The Demo Project is a simple App with an PARView and an MapView with a TabBar-Navigation.

h2. MyArViewController

This is a sub-class of PARViewController and handles all AR-related tasks including creation and management of the PARView.

The `loadView` and `viewDidLoad` methods handle the setup of the PARController (which is a singleton `[PARController sharedARController]`.

The `createARPoiObjects` method creates a number of test POIs based on the `DefaultPoiLabel.xib`

h2. Build Targets

* Debug Target

* Release Target