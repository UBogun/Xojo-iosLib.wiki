**Inherits from [AppleObject](https://github.com/UBogun/Xojo-iosLib/wiki/AppleObject)**  
**Memory leak check: not yet done**  
**Status: complete**
  
_This is an implementation of UIBezierPath, the iOS native class for vector shapes._  
  
## General information
Unlike iOSColor that is treated as a data type, containing mainly its color component values and an alpha value, AppleColor is a class built on AppleObject. In general, you can use it like iOSColor and in case make use of its many conversion features.  
Like usual for iOS, the color values are Doubles ranging from 0.0 to 1.0.  
iOSColor is an immutable object. If you want to change its values, you have to define another color.  
> **Please note that the conversions to different color modes (HSB, RGBA …) depend on the convertibility of the color into the desired color mode, and the properties (BlueValue, Brightness …) depend on that too. If a color is not convertible, the properties will be 0. You should check the _ConvertibleTo_ properties befoe you take the values for granted.** 
  
## Constructors
**Constructor** (aColor As AppleCGColor): Creates a new AppleColor from a CGColor.
