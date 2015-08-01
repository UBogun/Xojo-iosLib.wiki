**Inherits from [AppleObject](https://github.com/UBogun/Xojo-iosLib/wiki/AppleObject)**  
**Memory leak check: passed**  
**Status: Very incomplete**

This is an implementation of UIColor, the iOS native color class. It is currently only used for converting Xojo color to a system color and back but will be extended.

## Constructors
**Constructor** (AColor As Color): Returns an AppleColor with the values of a Xojo color.  
  
**Constructor** (anImage As AppleImage / iOSImage): Creates a "color" with the image tiled as background pattern.  
  
**Constructor** (Red As Double, Green As  Double, Blue As Double, Alpha As Double): Creates a new color with the defined values (ranging from 0 to 1).  


## Properties
**AlphaValue, RedValue, GreenValue, BlueValue** As Double (read-only): Returns the values of the alpha channel and the Red, Green and Blue values if applicable.  
  
**CGColor** As AppleCGColor (read-only): A CGColor representation of the color.  
  
**ConvertibleToRGB** As Boolean: Returns True if the color can be converted (or is defined in) RGB values.  
  
**toColor** As Color (read-only): Returns a Xojo Color if the color is convertible to RGB(A).  
  
  
## Methods
*ChangeAlpha** (alpha as double) As AppleColor: Returns a copy of the color with a new alpha value.  
  

  
## Shared Methods
**FromColor** (aColor As Color) As iOSLibColor: A convenience class method implementation for the Acolor As Color constructor to emulate Xojo new Framework behavior.