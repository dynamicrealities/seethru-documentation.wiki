<img align="left" width="64" height="64" src="https://i.imgur.com/cmZcWxS.png">

# Introduction
The Free Flying Camera is designed to be the type of camera you'd use for level editors, spectator views and similar needs. The camera can be controlled freely in 3D space and also limited to only work within a specific area as well.

# Settings
<img align="right" width="256" height="768" src="https://i.imgur.com/Y70tbKS.png">
All of the SeeThru Cameras come with some general settings that are always located at the top. These include:

* IsCameraActive: Whether the camera should be affected by input or not.
* UseUnscaledTime: Whether to use unscaled DeltaTime or not. All of the cameras make use of Unity's `Time.deltaTime` variable to tie Camera movement to the framerate. Setting this to true will allow for having the camera move independently of `Time.deltaTime` so it always moves at full speed.
* CursorLockMode - This variable decides how Unity will lock the mouse pointer to the screen (or not).
* IsCursorVisible - Whether the mouse cursor should be visible on screen or not.

## Controls
In the controls section you will find the options related to how you control the camera.

* UseAxisForMovement: Setting this to true will change the view so that ButtonSetup is no longer visible and is replaced with two fields used for Unity axis names. This should allow for hooking up a controller or joypad and set up its Axis' in the Unity editor for use with the camera.
* ButtonSetup - If UseAxisForMovement is false, then this field will be visible. It lists all the buttons that can be used to control this camera.

## Movement
In the movement section you will find the options related to how the camera moves.

* UseCage: If this is true, a new field will be shown called Cage. It takes a box collider as parameter. If a collider is provided then the camera can only ever move when it's inside of the cage. If it tries to move outside of the cage, it will be stopped before it can do so.
* Cage: This variable is visible if UseCage is set to true. It defines the bounds within which the camera can move if desired. Otherwise the camera can move wherever it wants without restrictions.

## Rotation
In the rotation section you will find the options related to how the camera rotates.

* InvertedRotation: Setting this to true will invert the rotation values it receives.
* HorizontalRotationAxis: The axis read to rotate the camera horizontally.
* VerticalRotationAxis: The axis read to rotate the camera vertically.

## Sensitivity
In the sensitivity section you will find the options related to the sensitivity values applied to the rotation axis.

* HorizontalSensitivity: The multiplication factor to use for the horizontal rotation sensitivity.
* VerticalSensitivty: The multiplication factor to use for the vertical rotation sensitivity.

# Speed
In the speed section you will find the options related to how fast the camera moves.

* MovementSpeed: How many unity units per second the camera moves.
* UseSmoothing: If this is set to true then the camera will smoothly decelerate to 0 once it stops receiving input. It also reveals the SmoothTime field.
* SmoothTime: If UseSmoothing is set to true, then this variable will decide how long it takes the camera to smoothly decelerate to 0 once input ceases.
* UseAxisForSpeed: If this is set to true then the camera will read an axis when the user decides to change their speed instead of reading the buttons provided in the ButtonsSetup. It also reveals the SpeedStepAxis field.
* SpeedStep: How many unity units per second the cameras speed is adjusted by when increasing/decreasing the speed.