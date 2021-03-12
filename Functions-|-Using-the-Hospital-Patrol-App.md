# Patrol Functionality
The robot's patrol consists of the following.

1. Go to a (the next) waypoint, while speaking and avoiding obstacles.
1. Wait at a waypoint and allow people to take dispenser while searching for people using its camera.
    1. If a person is found, talk to them and face them.
Repeat.

If Temi's Battery falls low, it will return to the home base to charge. More information on Temi's battery management can be read in the _Battery Management_ section below.
# Main Menu
The main menu is the customer-facing display. It contains the following elements.

* Top Bar
* Speech Box
* Emoji Face
* Red Button
* Information Button
* Language Buttons
* Operator Menu Button (invisible)

### Normal Operation
The `Main Menu` is where all of the normal operation of the app should occur. Press the Red Button on startup to start the patrol. The robot will patrol through its saved locations automatically. It will also return to the `Home Base` to charge and continue patrolling when it if fully charged.

### Switching Languages
Press any of the language buttons to change the language of the Speech Box. In this version, only the translations for the text `Take a moment to clean your hands` is available. All other text is in English.

Please note that the language switching buttons are disabled while the robot is moving.

### Displaying the Operator Menu
The `Operator Menu` contains controls for the robot that only staff should use. To access the menu, press and hold the bottom-left corner of the screen for about a second. Remember to go back to the `Main Menu` after using the `Operator Menu`.

### Viewing License Information
Press the _`i`_ button to view the required license information about assets this app uses. Remember to press Back to go back the `Main Menu`.

# Operator Menu
The `Operator Menu` contains controls that only staff should be able to use.

### Stopping the robot
Press the `STOP` button to emergency stop the routine. If the robot continues to move, tap Temi on the head to initiate following mode and stop its movement.

### Home Base Shortcut
You can quickly stop the routine and send Temi to the Home Base by tapping the `STOP AND RETURN TO THE HOME BASE` button.

### Restarting
You can restart the app by pressing the `RESTART` button. This should be your first call when troubleshooting. There are some functions that will not work until after a restart. For example, you need to restart the app after an emergency stop. On the occasion that pressing restart does not return you to the main menu, simply go to the Temi App Menu and select the `Hospital Patrol App` again.

### Accessing the User Manual and Wiki
Scan the QR code on the screen using your mobile device to go to the [GitHub code repository)[https://github.com/WatchdogSYG/FlindersTemi/] and view help documentation.

# Battery Management
Temi will automatically monitor its battery level and visit the home base as needed.

### Parameters
Temi uses these parameters to determine when it should charge.  

Temi will always go to charge when at or below `LOW`.  
Between `MED` and `FULL`, you can tell Temi to start the patrol immediately.  
Temi will start patrolling automatically when it reaches `FULL`, unless you have told it not to.

`LOW  =  25%`  
`MED  =  50%`  
`FULL = 100%`  

These parameters should not need to be changed often. If you require a change for some reason, re-install the application after editing the parameters in the `sample\src\main\res\values\DefaultOperationalParameters.xml` file.

### Low Battery on Startup
If Temi is on low battery when you try to start the patrol, it will ask you to charge it first. You can then follow the prompts to send Temi to the `Home Base`, or you can manually move Temi onto the `Home Base` charging station.

After Temi has reached full battery, it will begin its patrol as normal.

### Force Start Patrol
During normal operation, Temi will sometimes visit the `Home Base` to charge. It will charge to full battery and automatically return to patrolling. If the charge is above `MED = 50%`, Temi will provide you an option on the Main Menu to start the patrol immediately and continue as normal.

### Auto-start Toggle
While charging as part of its normal routine, Temi will provide you an option on the `Main Menu` to toggle the auto-start feature. Use this to tell Temi to stay at the home base after charging. You can then manually activate the patrol at any time.