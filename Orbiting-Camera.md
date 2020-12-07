<img align="left" width="64" height="64" src="https://i.imgur.com/qgpXXtO.png">

# Introduction
The Orbiting Camera is designed to be the type of camera you'd use in tandem with character controllers, object trackers and similar needs. The camera will always have a target that it needs to follow and will then let the user rotate around the object, always keeping it centered.

# Settings
<img align="right" width="256" height="512" src="https://i.imgur.com/6Ykr370.png">
All of the SeeThru Cameras come with some general settings that are always located at the top. These include:

* IsCameraActive: Whether the camera should be affected by input or not.
* UseUnscaledTime: Whether to use unscaled DeltaTime or not. All of the cameras make use of Unity's `Time.deltaTime` variable to tie Camera movement to the framerate. Setting this to true will allow for having the camera move independently of `Time.deltaTime` so it always moves at full speed.
* CursorLockMode - This variable decides how Unity will lock the mouse pointer to the screen (or not).
* IsCursorVisible - Whether the mouse cursor should be visible on screen or not.

# Target
This section only contains a single field related to what the Camera is supposed to fixate on.

* Target: the target that the camera will fixate on. This is a required field.

# Controls
In the controls section you will find the options related to how the camera controls.

* HorizontalAxis: What axis the camera will use for horizontal rotation.
* VerticalAxis: What axis the camera will use for vertical rotation.
* HorizontalSensitivity: How sensitive the horizontal rotation axis is.
* VerticalSensitivity: How sensitive the vertical rotation axis is.

## Distance
In the distance section you will find the options related to how the camera distances itself from its target.

* TargetDistance: The cameras current distance in Unity units. The distance will always be clamped between MinTargetDistance and MaxTargetDistance.
* MinTargetDistance: The minimum distance in Unity units the camera can have to its target.
* MaxTargetdistance: The maximum distance in Unity units the Camera can have to its target.
* DistanceAxis: Which axis to read to change the cameras distance to the target.
* DistanceStep: How many Unity units the camera should move away from its target per step.
* MultiplyByDistanceAxis: If this is set to true, it means that the Distance step will be multiplied by the axis delta value, so that the distance can grow or shrink, relative to how big the axis delta is. This is especially useful for controller setups as joysticks have many degrees of values between 0 and 1 rather than digital input from a keyboard that has values 0 or 1.

## Orbiting
In the orbiting section you will find the options related to how the camera orbits around its target.

* CollideWithEnvironment: If this is set to true, then the camera will attempt to change the distance it has to the target such that no geometry will ever between it and its target. Setting this to true will also reveal the ObstructionMask field.
* ObstructionMask: If CollideWithEnvironment is set to true this field is shown. It decides what collision layers the camera should check for collision.
* OrbitSpeed: How many degrees per second the camera can turn around its target.
* MinVerticalAngle: The minimum Vertical angle the camera can reach before it's stopped.
* MaxVerticalAngle: The maximum Vertical angle the camera can reach before it's stopped.
* StayBehindTarget: If this is set to true the camera will try to turn itself so that it is behind the target when it passes the camera. If it's false, the camera will stay fixed in one rotation and position at all times.

## Deviation
In the deviation section you will find the options related to whether the camera will allow the target to be off-center or not.

* UseTargetDeviation: If this is set to true, it will allow the target to be slightly off-center before the camera will start following again. If it's set to false the camera will stay in a fixed position relative to target. Setting it to true also shows the fields TargetDeviation and TargetCentering.
* TargetDeviation: This field is visible if UseTargetDeviation is set to true. It specifies how many Unity units the target can be off-center before the camera will start following the target again at a relatively fixed position.
* TargetCentering: This field is visible if UseTargetDeviation is set to true. The value specifies how far behind the camera can be relative to its target while following.