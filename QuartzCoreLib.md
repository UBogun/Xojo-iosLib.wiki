This is a module holding constants and external methods for QuartzCore API calls. It is used internally by iOSLib classes.  

It currently contains the API calls for CATransform3D structures. For a definition of the external methods, refer to Apple developer docs.  
  
  
##Classes
* [AppleCALayer](https://github.com/UBogun/Xojo-iosLib/wiki/AppleCALayer): The CoreAnimation layer of a view.  
 * AppleCASCrollLayer
 * AppleCATiledLayer
 * AppleCATextLayer
 * AppleCAEmitterLayer
 * AppleCAGradientLayer
* AppleCAAnimation
* AppleCAMediaTimingObject
* AppleCAMediaTimingFunction

  
## Stuctures
**CATransform3D** is a transformation matrix that is used for calculating optical transformations in 3D space on CALayers. When it is assigned to the _Transform_ property of a CALayer/iOSLibCALayer, the matrix is taken for calculations like scale, rotation or translation that is applied to the display before the content is drawn on screen.
The _CATransform3D32Bit_ structure is an internal helper structure because this structure is different on 32 and 64 bit systems. It is only used internally. You will only need to handle the 64bit structure always.