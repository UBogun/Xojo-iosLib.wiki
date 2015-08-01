**Inherits from ./.**  
**Memory leak check passed**  
**Status: Very incomplete**

This is an implementation of NSObject, the core class of objects in iOS. In most cases you will not use AppleObject directly but one of its subclasses. 

## Constructor
**Constructor**(): Creates a new iOSObject.  
   
**Constructor** (anId As Ptr): The constructor for receiving objects from system methods.  
  
## Properties
**ClassName** As CString (read-only): The internal name of the class.  
  
**Class_** As Ptr (read-only): A ptr to the instance's class. Mind the underscore!  
  
**DebugDescription** As Text (read-only): A string very useful for debug purposes. Tells you debug details about the object. In many cases, it is enough to inspect this property to gain insight on the object's settings.  
  
**Hash** As UInteger (read-only): A hash value for the object.  
  
**HasOwnership** As Boolean (read-only): This flag is internally set when iOSLib creates an iOS class. It is evaluated in the destructor to relase memory for self-created objects.  
  
**Id** As Ptr (read-only): The ptr to the object itself, in Xojo terms: The handle of the object.  
  
**isNIL** As Boolean (read-only): It would be great if you could check an iOS object for being NIL when returned from a system function. Sadly, you can't: The cunstructor will always return the Xojo base structure of the object. Instead of checking a retuned iOLibObject for being NIL, you should check this property. It returns true when _ID_ is NIL.  
  
**isProxy** As Boolean (read-only): True if the object's class does not inherit from NSObject. Useful, of course, rather in other classes where this property should be added.  
  
**MetaClass** As Ptr (read-only): A ptr to the object's class' metaclass.  
  
**MetaClassName** As CString (read-only): The name of the property above.  
  
**RetainCount** As UInteger (read-only): The ARC count of the object. Useful for debugging. A RetainCount of 0 should make you nervous on an existing object – it means the object can get out of scope anytime. RetainCount is increased by casting _Retain_ on ID and lowered by _Release_. But you should not tamper with it if you do not create own iOS Object implementations.  
  
**SuperClass** As Ptr (read-only): A ptr to the object's class' superclass.  
  
**SuperClassName** As CString (read-only): The name of the property above.  
  

## Methods
**AutoRelease**(): Like a delayed _Release_ call: The retaincount will be reduced by 1 when the Autorelease pool the object belongs to casts a release on its so-tagged children. _You will usually not call this method directly, only in custom controls and iOSUserControls.  
   
**CancelsPreviousPerformRequests**(): Cancels delayed _PerformSelector_ requests of the object that have not yet been called.  
  
**CGAffineTransformValueForKey** (Key As CFStringRef) As CGAffineTransform: Used for [Key Value Coding](https://developer.apple.com/library/prerelease/ios/documentation/General/Conceptual/DevPedia-CocoaCore/KeyValueCoding.html#//apple_ref/doc/uid/TP40008195-CH25-SW1), an Apple way of retrieving values of an object by sending the values' names to it. This method returns a CGAffineTransform structure.  
  
**ClassMethodImplementation** (Aselector As Ptr / CFStringRef) As Ptr: Returns a Ptr to the implementation of an object's class method or NIL if there is none.  
  
**ConformsToProtocol** (AProtocol As Ptr / AppleProtocol) As Boolean: Returns True if the object supports the features of a selected protocol.  
  
**Copy**() As iOSObject: Returns a copy of the object.  
  
**Equals** (AnotherObject As AppleObject / Ptr) As Boolean: Returns True if both objects are identical.  
  
**GeneralID** As Ptr (read-only): Part of the AppleGeneralObject Protocol which combines Foundation and CoreFoundation objects. Returns their individual ID or CFTypeRef ptr – in this case ID.  
  
**InstanceMethodImplementation** (Aselector As Ptr / CFStringRef) As Ptr: Returns a Ptr to the implementation of an object's instance method or NIL if there is none.  
  
**IsKindOfClass** (aClass As Ptr) As Boolean: True of the object is an instance of given class or an instance of any class that inherits from that class.  
  
**IsMemberOfClass** (aClass As Ptr) As Boolean: True if the object is an instance of given class.  
  
**IsSubclassOfClass** (aClass As Ptr) As Boolean: True if the object is a subclass of, or identical to, a given class.  
  
**MethodSignature** (ASelector As Ptr / CFStringRef) As AppleMethodSignature: Returns the method signature of a selector.  
  
**MutableArrayForKey** (Key A CFStringRef) As AppleMutableArray: Used for [Key Value Coding](https://developer.apple.com/library/prerelease/ios/documentation/General/Conceptual/DevPedia-CocoaCore/KeyValueCoding.html#//apple_ref/doc/uid/TP40008195-CH25-SW1), an Apple way of retrieving values of an object by sending the values' names to it. This method returns a mutable Array.
  
**MutableArrayForKeyPath** (Key A CFStringRef) As AppleMutableArray: Like above, but in this case you can pass a keypath, which means a dot-separated string defining the exact key in its hierarchy.  
  
**MutableCopy**() As AppleObject: Returns a mutable copy of the object.  
  
**PerformSelector** (ASelector As Ptr / CFStringRef, _opt._ anObject As AppleObject, _opt._ AnotherObject As AppleObject) As Ptr: Calls an instance method with two optional parameter objects and returns the result as a Ptr.  
  
**PerformSelector** (ASelector As Ptr / CFStringRef, delay as double, _opt._ anObject As AppleObject): Calls an instance method after delay seconds. Has no return value but an optional object parameter.  
  
**PerformSelector** (aSelector As Ptr / CFStringRef, opt. anObject As AppleObject, waituntilDone As Boolean): Calls an instance method with an optional Parameter as Appleobject, waiting for completion if WaltUntilDone = True. Has no return value.  
  
**PerformSelectorInBackground** (aSelector As Ptr / CFStringRef, opt. anObject As AppleObject): Calls an instance method on a background thread. Has no return value.  
  

  
