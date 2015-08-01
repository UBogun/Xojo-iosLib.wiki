**Inherits from [AppleObject](https://github.com/UBogun/Xojo-iosLib/wiki/AppleObject)**  
**Memory leak check: passed**  
**Status: complete**

This is an implementation of UIColor, the iOS native color class. Here you find many methods to convert one color type into another and to create background colors filled with a tiled image.

## Constructors
**Constructor** (aColor As AppleCGColor): Creates a new AppleColor from a CGColor.

**Constructor** (aColor As AppleCIColor): Creates a new AppleColor from a CIColor.

**Constructor** (AColor As Color): Returns an AppleColor with the values of a Xojo color.  
  
**Constructor** (anImage As AppleImage / iOSImage): Creates a "color" with the image tiled as background pattern.  
  
**Constructor** (Red As Double, Green As  Double, Blue As Double, Alpha As Double): Creates a new color with the defined values (ranging from 0 to 1).  


## Properties
**AlphaValue, RedValue, GreenValue, BlueValue** As Double (read-only): Returns the values of the alpha channel and the Red, Green and Blue values if applicable.  
  
**Hue, Saturation, Brightness** As Double (read-only): If _ConvertibleToHSB_ is True, you find here the HSB values of the color.
  
**WhiteValue** As Double: If _ConvertibleToGrayScale_ is true, returns the white value of the color.  
  
**CGColor** As AppleCGColor (read-only): A CGColor representation of the color.  
  
**ConvertibleToGrayScale** As Boolean: Returns True if the color can be converted to a grayscale color.  

**ConvertibleToHSB** As Boolean: Returns True if the color can be converted to HSBA.  
  
**ConvertibleToRGB** As Boolean: Returns True if the color can be converted (or is defined in) RGB values.  
  
**toColor** As Color (read-only): Returns a Xojo Color if the color is convertible to RGB(A).  
  
  
## Methods
**ChangeAlpha** (alpha as double) As AppleColor: Returns a copy of the color with a new alpha value.  
  
**CIColor**() As AppleCIColor: Returns the CIColor if the color was initialized with a CIColor. Else raises an exception.  
  
## Shared Methods
**FromColor** (aColor As AppleCGColor) As AppleColor: A convenience class method implementation for the Acolor As CGColor constructor to emulate Xojo new Framework behavior.  

**FromColor** (aColor As AppleCIColor) As AppleColor: A convenience class method implementation for the Acolor As CIColor constructor to emulate Xojo new Framework behavior.  
  
**FromColor** (aColor As Color) As AppleColor: A convenience class method implementation for the Acolor As Color constructor to emulate Xojo new Framework behavior.  
  
**FromGrayscale** (White As Double, Alpha As Double): Creates a new grayscale color.   
  
**FromHSBA** (Hue As Double, Saturation As Double, Brightness as Double, Alpha As Double) As AppleColor: Creates a new AppleColor from HSBA values.
  
**SetFill, SetStroke, SetStrokeAndFill**(): Sets the fill or stroke color of the current CGContext to the current color.  
   
  
## Shared Properties
**BlackColor, BlueColor, BrownColor, ClearColor, CyanColor, DarkGrayColor, DarkTextColor, GrayColor, GreenColor, GroupTableViewBackgroundColor, LightGrayColor, LightTextColor, MagentaColor, OrangeColor, PurpleColor, RedColor, WhiteColor, YellowColor** As AppleColor: Pre-defined system colors for easy access.  
