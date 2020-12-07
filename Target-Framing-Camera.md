<img align="left" width="64" height="64" src="https://i.imgur.com/2scDQI2.png">

# Introduction
The Target Framing Camera is designed to be the type of camera you'd use for 2.5D views, top-down games with multiple targets and similar needs. The camera will have a default position and will then try to fit in all of its targets within the camera frame while staying centered.

# Settings
<img align="right" width="256" height="324" src="https://i.imgur.com/rq1ELMU.png">
All of the SeeThru Cameras come with some general settings that are always located at the top. These include:

* IsCameraActive: Whether the camera should be affected by input or not.
* UseUnscaledTime: Whether to use unscaled DeltaTime or not. All of the cameras make use of Unity's `Time.deltaTime` variable to tie Camera movement to the framerate. Setting this to true will allow for having the camera move independently of `Time.deltaTime` so it always moves at full speed.
* CursorLockMode - This variable decides how Unity will lock the mouse pointer to the screen (or not).
* IsCursorVisible - Whether the mouse cursor should be visible on screen or not.

## Targets
In the targets section you will find the options related to the targets that the Camera will look at.

* DefaultTargeT: If the camera has no target to look at, it will look at this target.
* Targets: The list of targets for the camera to observe. Can either be set programmatically or manually through the drag-and-drop functionality of Unity.

## Distance
In the distance section you will find the options related to the distance parameters for the camera.

* Zoom: The Zoom factor of the camera. The higher it is, the more the camera will zoom out.
* CamMinDistance: The minimum distance in Unity units the camera should stay away from its targets. This is especially useful for the games where the camera might only have a single target most of the time.

## Smoothing
In the smoothing section you will find the options related to the cameras smoothing.

* UseSmoothing: If this is set to true then the camera will smoothly decelerate to 0 once it stops receiving input. It also reveals the SmoothTime field.
* SmoothTime: If UseSmoothing is set to true, then this variable will decide how long it takes the camera to smoothly decelerate to 0 once input ceases.