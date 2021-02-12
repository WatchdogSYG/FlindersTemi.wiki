You can reinstall the Hospital Patrol App for debugging or modification purposes. The software was tested on the following versions of underlying software:  

* `Robox Version :0`
* `OS Version :0`
* `SDK Version:0`

## Installing

1. Clone the APK from this repository to your machine.
1. Follow the tutorial on the main master branch [wiki](https://github.com/robotemi/sdk/wiki/Installing-and-Uninstalling-temi-Applications) to connect to Temi via wireless ADB.

## Parameters

There are parameters that you are likely looking to change. The Battery and Patrol parameters are stored in `sample\src\main\res\values\DefaultOperationalParameters.xml` and the strings and emoji options can be found in `\res\strings\*xml`. Please note that there is no Android Locale support and the language switching is manually programmed as there was only one line that was required to change.