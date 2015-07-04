**Inherits from [AppleCFObject](https://github.com/UBogun/Xojo-iosLib/wiki/AppleCFObject)**  
**Memory leak check: not yet done**  
**Status: Almost complete, pattern missing**  
  
A CGContext is a graphics class that is used by iOS to draw 2D image on screen. It is exactly what you get addressing the _Graphics_ property of a Xojo iOS control during its paint event. This is because UIView objects push their graphics context to the context stack before drawing into it. If you need to create a different context, you must use one of the other constructors.   
  
##Constructors
**Constructor** (Context As iOSGraphics): Creates a new AppleCGContext object from a graphics object.      

##Properties
**InterpolationQuality** As CGInterpolationQuality: Lets you change the interpolation quality of the context.  
  
**LineCap** As CGLineCap (write-only): Lets you choose between butt, round and square line caps for vector graphics drawn into the context.  
  
**NumberOfComponents** As UInteger (read-only): The number of color components including _Alpha_. So for a grayscale color, this property will be 2, 4 for RGB and 5 for CMYK.  
    
**toColor** As Color: Convenience property for transformations into Xojo color.  
  
##Methods
**Copy**() As AppleCGColor: Returns a copy of the color.    
     
**ChangeAlpha** (Alpha As Double) As AppleCGColor: Returns a copy of the color with a new alpha value.    
 
**Equals** (anotherColor As AppleCGColor) As Boolean: Returns true if both colors are the same.  
  
##Shared Properties
**BlackColor**, **ClearColor**, **WhiteColor** As AppleCGColor (read-only): Fast access to predefined colors.  
  
##Shared Methods
**FromColor** (aColor As Color) As AppleCGColor: Convenience class method for getting a CGColor from a Xojo Color.