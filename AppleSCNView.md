**Inherits from [AppleView](https://github.com/UBogun/Xojo-iosLib/wiki/AppleView)**  
**Memory leak check: not yet done.**  
**Status: in progress.**

_This is an implementation of SCNView, a UIView subclass that is the basic view subclass for displaying 3D content created by SceneKit.    
For easier access, you will usually want to use the **iOSLibSCNView** custom control._  
    
## General information
[SceneKit Framework description](https://developer.apple.com/library/ios/documentation/SceneKit/Reference/SceneKit_Framework/index.html#//apple_ref/doc/uid/TP40012283)
  

## Xojo integration
For easier handling, the custom control **iOSLibSCNView** is available.     
  
## Constructor
**Constructor** (Frame As FoundationFramework.NSRect): Creates a new SCNView object.  
_Options for selecting an engine, availabe from iOS 9.0 onwards, are not yet implemented_  
  
## Properties
**AllowsCameraControl** As Boolean: If True, the user can change the camera with gestures. Default False.  
  
**AntialiasingMode** As SCNAntialiasingMode: Lets you select between different type of smoothing. Default None.  
  
SCNAntialiasingMode | Definition
-----------|-------------
None | No antialiasing
Multi2x | Antialiasing with 2 samples per pixel
Multi4x | Antialiasing with 4 samples per pixel
  
**AutoEnablesDefaultLighting** As Boolean: If true, SceneKit automatically adds and places an omnidirectional light source when rendering scenes that contain no lights or only contain ambient lights. Default False.  
  
**DebugOptions** As AppleSCNDebugOptions: Options for drawing overlay content in a scene that can aid debugging. Available since iOS 9.0.  
  
###AppleSCNDebugOptions
is a helper class that basically just encompasses a UInteger and offers computed properties to change the bits. The avaialable bits are:  
* _ShowPhysicsShapes_  
* _ShowBoundingBoxes_  
* _ShowLightInfluences_  
* _ShowLightExtents_  
* _ShowPhysicsFields_
* _ShowWireframe_  
Shared constructors for NoOptions and AllOptions are available too.  
  
**EAGLContext** As AppleEAGLContext: If you use OpenGL ES for custom rendering, you can use this property to share OpenGL ES resources between the context used for rendering the scene and other OpenGL ES contexts your app uses. SceneKit automatically shares its own OpenGL ES resources between multiple SCNView instances in your app as needed.  
  
**JitteringEnabled** As Boolean: Jittering is a process that SceneKit uses to improve the visual quality of a rendered scene. While the scene’s content is still, SceneKit moves the pointOfView location very slightly (by less than a pixel in projected screen space). It then composites images rendered after several such moves to create the final rendered scene, creating an antialiasing effect that smooths the edges of rendered geometry. Default False.  
  
**Loops** As Boolean: Whether SceneKit restarts the scene time after all animations in the scene have played.  
  
**Playing** As Boolean: Whether the scene is playing. If False (the default), SceneKit does not increment the scene time, so animations associated with the scene do not play.   
  
**PointOfView** As AppleSCNNode: The node from which the scene’s contents are viewed for rendering. Usually a SCNCamera or SCNLight-Spotlight.  
  
**PreferredFramesPerSecond** As Integer: SceneKit chooses an actual frame rate that is as close as possible to your preferred frame rate based on the capabilities of the screen the view is displayed on. Default 60.  
  
**RenderingAPI** As SceneKitFramework.RenderingAPI: The graphics technology SceneKit uses to render the scene. (read-only). Available since iOS 9.0.  
  
RenderingAPI | Definition
------ | --------
Metal | Use the Metal framework for SceneKit rendering. Metal provides improved graphics performance on supported devices, allows you to integrate GPU-compute tasks into a rendering workflow, and provides the same API in both iOS and OS X.
OpenGLES2 | Use the OpenGL ES 2.0 API for SceneKit rendering in iOS. This option is available on all iOS devices supporting SceneKit. If you request the Metal rendering API for an SCNView object on a device that does not support Metal, SceneKit falls back to the OpenGL ES 2.0 API.  
  
**Scene** As AppleSCNScene: The scene to be displayed in the view.  
  
**SceneTime** As Double: The current scene time.  
  
**ShowsStatistics** As Boolean: Whether SceneKit displays rendering performance statistics in an accessory view.

