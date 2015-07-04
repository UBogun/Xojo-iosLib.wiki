**Inherits from [AppleCFObject](https://github.com/UBogun/Xojo-iosLib/wiki/AppleCFObject)**  
**Memory leak check: not yet done**  
**Status: Complete**  
  
CGColor is the CoreGraphics color object. Higher level Apple APIs demand a UIColor usually. CGColor is not toll-free bridgeable with it but you will find conversion methods between both.  
  
In contrast to Xojos Color data type CGColor uses a colorspace, which means you can create real grayscale as well as CMYK colors.  
  
_Please note that while Xojo colors use one byte Integer values for each color property, Apple uses a double ranging between 0 and 1._  
  
##Constructors
**Constructor** (aColor As Color): Creates a new AppleCGColor from a Xojo color.  
  
**Constructor** (gray as Double, alpha as double): Creates a new grayscale color.  

**Constructor** (red as Double, green as Double, blue as double, alpha as double): Creates a new RGB color.  
  
**Constructor** (cyan as Double, magenta as Double, yellow as double, black as double, alpha as double): Creates a new CMYK color.    

##Properties
_The following color properties are only available in their respective ColorSpace, meaning you can only read the gray value if you examine a CGColor that was created with grayscale colorspace. In each other case they will return 0._  

**Alpha**, **Black**, **Blue**, **Cyan**, **Gray**, **Green**, **Magenta**, **Red**, **Yellow** As Double (read-only): The color property value if the color is of the matching colorspace.  
  
**ColorSpace** As AppleCGColorSpace (read-only): Guess what?  
  
**NumberOfComponents** As UInteger (read-only): The number of color components including _Alpha_. So for a grayscale color, this property will be 2, 4 for RGB and 5 for CMYK.  
  
  
  
**isRect** As Boolean (read-only): True if the path is a rectangle.  
  
**PathBoundingBox** As NSRect (read-only): Returns the path bounding box of the path. The path bounding box is the smallest rectangle completely enclosing all points in the path but not including control points for Bézier and quadratic curves.  

  
##Methods
**Apply** (Userdata as Ptr, Handler as Ptr): Calls a custom method on each of the path's Pathelements.  
See _PathApplyTemplate_ in the library for a method template that you could call.  
     
**ContainsPoint** (aPoint as NSPoint, _opt._ EvenOddFill As Boolean = True, _opt._ Transform as CGAffineTransform) As Boolean: Returns True if the path contains aPoint. If _EvenOddFill_ Is False, the Winding Fill rule is used for determining the path content. If you supply the Function with a CGAffine property, aPoint is transformed before calclulating the result.  
 
**Copy**(_opt._ Transform as CGAffineTransform): Returns a copy of the path. If you supply a CGAfiineTransform structure, the path copy is transformed.  
  
**DefineCallBackFunction** (InfoPtr As Ptr, PathElement As CGPathElement): See _Apply._ In this case, lets you perform the method on a selected element.  
  
**Equals** (anotherPath As AppleCGPath) As Boolean: Returns true if both paths are equal.  
  
**isRectangle** (aRect as NSRect) As Boolean: Like the _isRect_ property, but returns a cgpath rectangle too if the path is a rectangle.  
  
**MutableCopy**() As AppleCGMutablePath: Returns a mutable copy of the path.
 