**Inherits from [iOSLibObject](https://github.com/UBogun/Xojo-iosLib/wiki/iOSLibObject)**  
**Memory leak check: passed**  
**Status: Very incomplete**

This is an implementation of UIColor, the iOS native color class. It is currently only used for converting Xojo color to a system color and back but will be extended.

## Constructor
**Constructor** (AColor As Color): Returns an iOSLibColor with the values of a Xojo color.  
  
## Properties
**AlphaValue, RedValue, GreenValue, BlueValue** As Double (read-only): Returns the values of the alpha channel and the Red, Green and Blue values if applicable.  
  
**ConvertibleToRGB** As Boolean: Returns True if the color can be converted (or is defined in) RGB values.  
  
**toColor** As Color (read-only): Returns a Xojo Color if the color is convertible to RGB(A).
  
## Shared Methods
**FromColor** (aColor As Color) As iOSLibColor: A convenience class method implementation for the Acolor As Color constructor to emulate Xojo new Framework behavior.