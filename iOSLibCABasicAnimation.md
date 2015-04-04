**Inherits from [iOSLibCAPropertyAnimation](https://github.com/UBogun/iOSLib/wiki/iOSLibCAPropertyAnimation)**  
**Status:  incomplete, a few more animatable properties are missing**  
**Memoryleak test: very tiny leak**
  
CABasicAnimation is the CAAnimation subclass you will use most often of all types. It is meant for animating a single property of a CoreAnimationLayer. You create it with one of the Constructors and attach it to a iOSLibCALayer with its _AddAnimation_ method, or you stack them up in an _iOSLibAnimationGroup_ and add this one.

 
##Constructor
**Constructor** (Key as Properties, fromValue As ValueType, toValue As ValueType): This is the scheme each constuctor follows. The currently animatable properties are listed in iOSLibCAAnimation.properties. Chose one of them and add the appropriate start- and endvalue. For example:  
* Dim myAnimation As New iOSLibCABasicAnimation (iosLibCABasicAnimation.properties.BackgroundColor, startColor (As iOSLibCGColor), endColor (As iOSLibCGColor) creates an animation for the backgroundcolor of the layer.  
  
## Properties
**ByValue** As iOSLibGeneralObject: An optional value of the same kind you created the animation with that is taken into account when performing the animation.
  
**FromValue** As iOSLibGeneralObject: The startvalue you passed to the constructor.
  
**ToValue** As iOSLibGeneralObject: The endvalue you passed to the constructor.
  
