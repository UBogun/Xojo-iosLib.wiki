**Inherits from [iOSLibCFObject](https://github.com/UBogun/Xojo-iosLib/wiki/iOSLibCFObject)**  
**Memory leak check: passed**  
**Status: incomplete*

This is an implementation of CGColorSpace, a Core Foundation type for handling colorspaces. It is needed by some other CGColor classes.

## Constructors
**Constructor** (): Returns a CGColorSpace in the iOS native colorspace, DeviceRGB.
    
## Properties
**BaseColorSpace** As iOSLibColorSpace (read-only): The base color space if the colorspace itself is a patterned or indexed colorspace, otherwise NIL.
  
**ColorSpaceModel** As CGColorSpaceModel (read-only): The colorspace model.
  
**ColorTableCount** As UInteger (read-only): The number of color entries if the colorspace is an indexed one.  
  
**Name** As Text (read-only): The name used to create the colorspace, if one.  
  
**NumberOfComponents** As UInteger (read-only): The number of color components in this colorspace excluding Alpha.  