# Known Issues

* The animation on the sources screen is skipped due to implementation of the activity
* The build process is slow as Travis doesn't cache the Android SDK, migrating to another CI that supports either this or parallel jobs for the different modules would help
* Upgrades from version `<=1.2` (Build code 2) to version `>=1.3` (Build code 3) do not properly migrate the sources, this can be fixed by clearing the data on the device or by writing a migration script on the database in the app
* Sources do not get updated in the app when they get updated on the server