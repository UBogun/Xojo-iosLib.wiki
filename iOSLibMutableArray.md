**Inherits from [iOSLibArray](https://github.com/UBogun/Xojo-iosLib/wiki/iOSLibArray)**  
**Memory leak check: not yet done**  
**Status: Very incomplete**

This is an implementation of NSMutableArray, the iOS native mutable class for arrays.  
_iOSLibMutableArray is interchangeable with **iOSLibCFMutableArray**_ 

## Constructors
**Constructor** (): Returns an empty unchangeable array.  
  
**Constructor** (Capacity as UInteger): Returns an empty array prepared for Capacity items.  
 
**Constructor** (Id As Ptr): For receiving NSArrays from iOS methods.    
  
## Methods
**AddObject** (anObject As iOSLibGeneralObject): Appends anObject to the array.
  
**AddObject** (aPointer As Ptr): Appends the Ptr value to the array.