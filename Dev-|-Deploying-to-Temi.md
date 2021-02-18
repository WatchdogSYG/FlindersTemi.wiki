You can reinstall the Hospital Patrol App for debugging or modification purposes. The software was tested on the following versions of underlying software:  

* `Robox OS Version____: 123.75`
* `Launcher OS Version_: 14312`
* `SDK Version_________: 0.10.71`
* `Firmware Version____: 20201216.154352`

Avoid updating the system software unless necessary. The Hospital Patrol App has only been tested on the above versions.
## Installing

1. Clone the APK from this repository to your machine.
1. Follow the tutorial on the main master branch [wiki](https://github.com/robotemi/sdk/wiki/Installing-and-Uninstalling-temi-Applications) to connect to Temi via wireless ADB.

## Parameters

There are parameters that you are likely looking to change. The Battery and Patrol parameters are stored in `sample\src\main\res\values\DefaultOperationalParameters.xml` and the strings and emoji options can be found in `\res\strings\*xml`. Please note that there is no Android Locale support and the language switching is manually programmed as there was only one line that was required to change.