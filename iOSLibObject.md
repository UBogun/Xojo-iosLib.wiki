**Inherits from ./.**  
**Memory leak check passed**  
**Status: Very incomplete**

This is an implementation of NSObject, the core class of objects in iOS. In most cases you will not use iOSObject directly but one of its heirs. 

## Constructor
**Constructor**(): Creates a new iOSObject.  
**Constructor** (anId As Ptr): The constructor for receiving objects from system methods.  
  
## Properties
**ClassName** As CString (read-only): The internal name of the class.  
  
**Class_** As Ptr (read-only): A ptr to the instance's class. Mind the underscore!  
  
**DebugDescription** As Text (read-only): A string very useful for debug purposes. Tells you debug details about the object. In many cases, it is enough to inspect this property to gain insight on the object's settings.  
  
**HasOwnership** As Boolean (read-only): This flag is internally set when iOSLib creates an iOS class. It is evaluated in the destructor to relase memory for self-created objects.  
  
**Id** As Ptr (read-only): The ptr to the object itself, in Xojo terms: The handle of the object.  
  
**isNIL** As Boolean (read-only): It would be great if you could check an iOS object for being NIL when returned from a system function. Sadly, you can't: The cunstructor will always return the Xojo base structure of the object. Instead of checking a retuned iOLibObject for being NIL, you should check this property. It returns true when _ID_ is NIL.  
  
**RetainCount** As UInteger (read-only): The ARC count of the object. Useful for debugging. A RetainCount of 0 should make you nervous on an existing object – it means the object can get out of scope anytime. RetainCount is increased by casting _Retain_ on ID and lowered by _Release_. But you should not tamper with it if you do not create own iOS Object implementations.  
  
## Methods
**Copy**() As iOSObject: Returns a copy of the object.  