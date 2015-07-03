**Inherits from CFObject**  
**Memory leak check: not yet done**  
**Status: About a quarter done**  
  
CGPath, also referred to as QuartzPath, is the immutable form of a vector path, much like Xojo's iOSPath (but this is mutable). iOSPath implements UIBezierPath, therefore it is very probable CGPath and its subclasses give you faster methods (but this is an untested statement).  
  
Creating an immutable path would be quite senseless if you couldn't define it afterwards. Therefore there's no creator here. You would rather use this class for examining returned path objects. For real use, the subclass AppeCGMutablePath and the different other specialized subclasses will be a bit slower but mutable.  
  
##Properties
**BoundingBox** As NSRect (read-only): Returns the bounding box of the path.  
  
**CurrentPoint** As NSPoint (read-only): The current point of the path in path coordinates.  
  
**isEmpty** As Boolean (read-only): Exactly what the name suggests.  
  
**isRect** As Boolean (read-only): True if the path is a rectangle.  
  
**PathBoundingBox** As NSRect (read-only): Returns the path bounding box of the path. The path bounding box is the smallest rectangle completely enclosing all points in the path but not including control points for Bézier and quadratic curves.  

  
##Methods
**PtrAtIndex** (Index As Integer) As Ptr: Returns the element at array position Index in form of a pointer.  
 