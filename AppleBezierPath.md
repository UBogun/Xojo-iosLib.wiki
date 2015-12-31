**Inherits from [AppleObject](https://github.com/UBogun/Xojo-iosLib/wiki/AppleObject)**  
**Memory leak check: not yet done**  
**Status: complete**
  
_This is an implementation of UIBezierPath, the iOS native class for vector shapes. It is exactly the same class that is used for Xojo’s iOSPath class, only that AppleBezierPath has all of the class feature's available. It would have been nicce to add the features as additions via a module only, but I haven't found a way to retrieve the handle of an iOSPath object yet. So, sadly, both are not interchangeable, although they can be used together for graphics purposes._  
  
## General information
Compared to iOSPath you will find a few more construction features, more fine-tunings and the ability to draw directly into an AppleCGContext object, plus the conversion to and from AppleCGPaths. Sadly, because of the limitations stated above, there is no conversion between iOSPath and AppleBezierPath at this moment.  
  
## Constructors
**Constructor** (): Creates and returns a new BezierPath object.  
  
**Constructor** (ARect as FoundationFramework.NSRect): Creates and returns a new BezierPath object initialized with a rectangular path.  
  
## Properties
**Bounds** As FoundationFramework.NSRect (read-only): The bounding rectangle of the path.  
  
**CGPath** As AppleCGPath: The Core Graphics representation of the path. Can also be used to define the AppleBezierpath via a AppleCGPath.  
  
**CurrentPoint** As FoundationFramework.NSPoint (read-only): The current point in the graphics path.  
  
**Empty** As Boolean (read-only): True if the path object contains no elements.  
  
**Flatness** As Double: The factor that determines the rendering accuracy for curved path segments.  
![Flatness](https://github.com/UBogun/Xojo-iosLib/blob/master/WikiImages/FlatnessValues.png)  
_A curved path with a flatness of 0 (in red) and the same path with a flatness of 500 (in black)_  
