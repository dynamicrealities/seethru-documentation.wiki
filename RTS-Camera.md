<img align="left" width="64" height="64" src="https://i.imgur.com/Kh6HnZT.png">

# Introduction
The RTS Camera is designed to be the type of camera you'd use for top-down games with multiple targets, real-time strategy, adventure games and similar needs. The camera will have a default height and rotation and will then keep those constant while moving the camera along the chosen horizontal plane.

# Settings
<img align="right" width="256" height="424" src="https://i.imgur.com/Y0GFGIv.png">
All of the SeeThru Cameras come with some general settings that are always located at the top. These include:

* IsCameraActive: Whether the camera should be affected by input or not.
* UseUnscaledTime: Whether to use unscaled DeltaTime or not. All of the cameras make use of Unity's `Time.deltaTime` variable to tie Camera movement to the framerate. Setting this to true will allow for having the camera move independently of `Time.deltaTime` so it always moves at full speed.
* CursorLockMode - This variable decides how Unity will lock the mouse pointer to the screen (or not).
* IsCursorVisible - Whether the mouse cursor should be visible on screen or not.

## Axis
In the axis section you will find the options related to how the camera will calculate its horizontal plane.

* AxisSetup: This field decides what is considered the horizontal plane for the camera to move on. The two axis chosen will act as "forward" and "right" while the axis not shown in the chosen axis setup will act as "up". This means that the horizontal plane can be defined arbitrarily if needed.

## Controls
In the controls section you will find the options related to how the camera will be controlled.

* UseMouseForMovement: If this is set to true it will use the edges of the screen as trigger areas for the mouse to move into. If the mouse do move into these trigger areas, it'll make the screen move in that direction. If it's set to false, it will make use of buttons to achieve the same thing. When setting this to true it reveals the MouseBoundaries and ZoomAxis fields. When it's false it reveals the ButtonSetup field.
* ButtonSetup: If UseMouseForMovement is set to false this field is shown. It allows you to set the keys you want to use to control this camera, rather than using the mouse.
* ZoomStep: How far the camera will zoom in or out with each step.

## Movement
In the movement section you will find the options related to how the camera will move.

* Speed: The cameras movement speed in Unity units per second.
* UseSmoothing: If this is set to true then the camera will smoothly decelerate to 0 once it stops receiving input. It also reveals the SmoothTime field.
* SmoothTime: If UseSmoothing is set to true, then this variable will decide how long it takes the camera to smoothly decelerate to 0 once input ceases.

## Rotation
In the rotation section you will find the options related to how the camera will rotate, and if it even can rotate in the first place.

* CanRotate: If this is set to true then the camera can rotate around its up axis. Setting this to true will show the RotationStep, RotatateClockwise, RotateCounterClockwise and RotationLerpTime fields.
* RotationStep: How many degrees the camera will rotate around its up axis.
* RotateClockwise: What button to use to trigger a clockwise rotation.
* RotateCounterClockwise: What button to use to trigger a counter-clockwise rotation.
* RotationLerpTime: How long it should take the camera to do the rotation.

## Debug Options
In the debug options section you will find the options that can whelp debug some of the RTS Camera settings.

* ShowMouseBoundaries: If UseMouseForMovement is set to true then this debug option is available. Setting it to true will draw a rectangle on screen which represents the trigger areas described in the Controls section of this wiki. The lines can be moved by adjusting the values in the MouseBoundaries field.
* ShowDirectionLines: Setting this to true will reveal four colored lines which showcases the computed horizontal plane of the camera. Red is forwards, Green is backwards, Red is Left and Yellow is Right.