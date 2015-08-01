This is a module holding constants and external methods for QuartzCore API calls. It is used internally by iOSLib classes.  

It currently contains the API calls for CATransform3D structures. For a definition of the external methods, refer to Apple developer docs.  
  
  
##Classes
* [AppleCALayer](https://github.com/UBogun/Xojo-iosLib/wiki/AppleCALayer): The CoreAnimation layer of a view.  
 * AppleCASCrollLayer
 * AppleCATiledLayer
 * AppleCATextLayer
 * AppleCAEmitterLayer
 * AppleCAGradientLayer
* [AppleCAAnimation](https://github.com/UBogun/Xojo-iosLib/wiki/AppleCAAnimation): CAAnimation, the base class for CoreAnimations. Not useful by itself. 
 * [AppleCAAnimationGroup](https://github.com/UBogun/Xojo-iosLib/wiki/AppleCAAnimationGroup): Implementation of CAAnimationGroup, a class to collect several CoreAnimations into one.
  * [AppleCABasicAnimation](https://github.com/UBogun/Xojo-iosLib/wiki/AppleCABasicAnimation): Implementation of CABasicAnimation, a CoreAnimation class for animating CALayer properties.
* AppleCAMediaTimingObject
* AppleCAMediaTimingFunction

 


* [iOSLibCAPropertyAnimation](https://github.com/UBogun/Xojo-iosLib/wiki/iOSLibCAPropertyAnimation): A subclass of CAAnimation which is itself the subclass for the Core Animations you will be able to use.
* [iOSLibCAMediaTimingFunction](https://github.com/UBogun/Xojo-iosLib/wiki/iOSLibCAMediaTimingFunction): Implementation of CAMediaTimingFunction, a helper class for Core Animations.
  
## Stuctures
**CATransform3D** is a transformation matrix that is used for calculating optical transformations in 3D space on CALayers. When it is assigned to the _Transform_ property of a CALayer/iOSLibCALayer, the matrix is taken for calculations like scale, rotation or translation that is applied to the display before the content is drawn on screen.
The _CATransform3D32Bit_ structure is an internal helper structure because this structure is different on 32 and 64 bit systems. It is only used internally. You will only need to handle the 64bit structure always.