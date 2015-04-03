**Inherits from [iOSLibObject](https://github.com/UBogun/Xojo-iosLib/wiki/iOSLibObject)**  
**Memory leak check: not yet done**  
**Status: Very incomplete**

This is an implementation of NSArray, the iOS native class for arrays.  
_NSArray is an immutable class, you will need it usually only for iOS methods returning arrays. If you want to create a NSArray on your own, refer to the **iOSLibMutableArray** class._  
_iOSLibArray is interchangeable with **iOSLibCFArray**_ 

## Constructor
**Constructor** (): Returns an empty unchangeable array.  
  
**Constructor** (Id As Ptr): For receiving NSArrays from iOS methods.  
  
## Properties
**Count** As UInteger (read-only): The number of items the array contains.  
  
## Methods
**ObjectAtIndex** (Index As UInteger) As iOSLibObject: Returns the object at array position Index as iOSLibObject.  
  
**PtrAtIndex** (Index As UInteger) As Ptr: The same as above but returns a Ptr.  
  
**TextAtIndex** (Index As UInteger): Again the same but returns the value as a Text data type.  
  
**toPtrArray**() As core.Array: Returns the array as a xojo.Core.Array of Ptr.  
  
**toTextArray**() As core.Array:  Returns the array as a xojo.Core.Array of Text.  