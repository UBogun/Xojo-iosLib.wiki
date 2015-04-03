**Inherits from [iOSLibCFObject](https://github.com/UBogun/Xojo-iosLib/wiki/iOSLibCFObject)**  
**Memory leak check: passed**  
**Status: incomplete, pattern methods not yet implemented**

This is an implementation of CGColor, a Core Foundation type for handling colors, sometimes being referred to as QuartzColor. Please see the notes on CFTypeObject.  

## Constructors
**Constructor** (AColor As Color): Returns an iOSLibCGColor with the values of a Xojo color.  
  
**Constructor** (Cyan As Double, Magenta As Double, Yellow As Double, Black As Double, Alpha As Double): Creates a CMYK iosLibCGColor with the values supplied).  
  
**Constructor** (Red As Double, Green As Double, Blue As Double, Alpha As Double): Creates a RGB iosLibCGColor with the values supplied).  
  
**Constructor** (Gray As Double, Alpha As Double): Creates a grayscale iosLibCGColor with the values supplied).  
  
## Properties
**Alpha, Red, Green, Blue, Cyan, Magenta, Yellow, Black, Gray** As Double (read-only): The values of the alpha channel and the appropriate colors *if* the color follows the needed scheme – in other words, gray for a RGB color always returns 0 and vice versa.
  
**ColorSpace** As iOLibCGColorSpace (read-only): The colorspace of the color.  
  
**NumberOfComponents** As UInteger (read-only): A count of the color components + Alpha.  
  
**toColor** As Color (read-only): Returns a Xojo Color if the color is convertible to RGB(A).
  
## Shared Methods
**FromColor** (aColor As Color) As iOSLibCGColor: A convenience class method implementation for the Acolor As Color constructor to emulate Xojo new Framework behavior.  
  
##Shared Properties
**BlackColor, ClearColor, WhiteColor** As iOSLibCGColor 8read-only): predefined color constants.