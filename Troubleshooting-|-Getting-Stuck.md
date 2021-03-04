# Navigation
Temi may occasionally get stuck during navigation. The following text will provide troubleshooting advice for scenarios that may occur. If none of these troubleshooting tips are of use, consider troubleshooting via the [Help Desk](https://www.robotemi.com/helpdesk/), or contacting [Customer Support](https://www.robotemi.com/contact/).

## Temi is going into a place where it shouldn't.
* Tap Temi on the head to stop its navigation and activate follow mode. You may have to restart the app after.
* Set a Virtual Wall to prevent Temi going into certain places.
* Define a path that Temi should follow from one waypoint to another.

## Temi is calling out for help.  
* Press dismiss on the screen. Restart the app through the app menu. Start the patrol again.

## Temi is silent, not moving and is asking for help on the screen.  
* Press dismiss on the screen. Restart the app through the app menu. Start the patrol again.

## There are too many people around and Temi can't find a way through.  
* Temi may be able to find its way through after a while, or after some space is cleared. It is fine to leave Temi to calculate the correct path.

## Temi keeps hitting an object as it goes past.  
Temi may not be able to see the object using its camera, range sensors, or LIDAR sensor. You can see the positions of these in the Temi User Manual.
* Remove the object from Temi's Path.
* If you cannot remove the object from Temi's Path, go to the `Map Editor` to manually define a path that Temi should follow.
* Alternatively, go to the Map Editor to manually define a Virtual Wall that Temi should avoid.

## Temi is stuck, or has inaccurate navigation while in a wide open space.  
Temi requires obstacles and walls to accurately pathfind through the world. If it is too far away from an obstacle or wall, it may have trouble determining its position.
* Try placing an object safely in the open space.
* If the above is not feasible or safe, go to the `Map Editor` and manually define a path that Temi should follow.
* If the above does not help, consider choosing a different set of waypoints for patrolling.

## Temi is stuttering on the spot as it tries to go to a waypoint.   
* Temi may be stuck on a Virtual Wall. If a Virtual Wall is too close to a Path, wall, obstacle, or waypoint then Temi may not be able to calculate a path. Try modifying the virtual wall, path, waypoint or your surroundings.
* Temi may be too far from the `Home Base`. Temi needs the `Home Base` to use as a reference point for some of its signals. Try removing signal blocking obstacles between Temi and the `Home Base`, or move the `Home Base` closer to the area of operation.  
    **IMPORTANT**: Moving the `Home Base` will require you to remap your surroundings.

## Temi can't dock onto the `Home Base` automatically.  
* Make sure there are no obstacles or wires close to the `Home Base`.
* Make sure the wall facing the back of the `Home Base` does not have unusual patterns on it (reflective surfaces or materials etc.)
* Try moving the Home Base to a different location.  
    **IMPORTANT**: Moving the `Home Base` will require you to remap your surroundings.

## Temi can't reach a waypoint.  
* Temi may not be able to solve a path around a Virtual Wall. Try modifying the virtual wall, path, waypoint or your surroundings.
* Try moving the waypoint location closer, or to a location that may be easier to reach.
* Temi may be too far from the Home Base. Temi needs the Home Base to use as a reference point for some of its signals. Try removing signal blocking obstacles between Temi and the `Home Base`, or move the `Home Base` closer to the area of operation.  
    **IMPORTANT**: Moving the `Home Base` will require you to remap your surroundings.

# Software
## The button on the `Main Menu` is not visible.
* This may be because you've started the patrol, Temi got stuck, or Temi was forcefully terminated. Try restarting the `Hospital Patrol App` via the `Operator Menu`.
* Try restarting the machine by tapping the power button on the neck.

## I can't turn off `Auto-start` when charging.
* `Auto-start` is locked to `ON` when charging after going back to the home base from a manual recall. If you really want to turn `Auto-start` off, just restart the app.

## I can't change the language.
* Language buttons are locked while in transit between waypoints. Wait until Temi is stationary.
* At this time, only the `Take a moment to clean your hands` prompt is translated. All other text is in English.

## The robot is making a sort of beeping noise when moving.
* This is normal. It should not affect the performance of the robot. Unfortunately, I cannot find a way to prevent this from happening.

## The software is acting weirdly and I can't press anything on the screen.
* If the software is glitching, tap the follow button on Temi's head to stop the robot's movement. Proceed to restart the machine using the power button.

## Something else is wrong.

Consider the following:


* Try restarting the machine.
* Try re-uploading the `Hospital Patrol App`.
* Contact [Customer Support](https://www.robotemi.com/contact/).
* Raise an issue on the [FlindersTemi Github Repository](https://github.com/WatchdogSYG/FlindersTemi/) or the [Temi SDK Github Repository](https://github.com/robotemi/sdk/wiki).

