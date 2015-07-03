CoreFoundation contains basic iOS classes. Many objects can be replaced with their higher-level Foundation counterparts. CoreFoundation is part of the AppleSharedCore folder which means the classes are absolutely identical to the respective Mac OS X classes.  
_Please note you will find no respective classes in iOS. Foundation and CoreFoundation handle the methods via pointers only. I have built these classes as an analogy to UIKit and AppKit objects._   
  
##Classes
* [AppleCFObject](https://github.com/UBogun/Xojo-iosLib/wiki/AppleCFObject): Base definitions for CoreFoundation and similar classes. Other CF classes inherit from CFObject.  

***  
* [AppleCFArray](https://github.com/UBogun/Xojo-iosLib/wiki/AppleCFArray): CoreFoundation class for immutable arrays.  
* [AppleCFData](https://github.com/UBogun/Xojo-iosLib/wiki/AppleCFData): A CoreFoundation class holding data in form of an immutable memory block.  
* [AppleCFString](https://github.com/UBogun/Xojo-iosLib/wiki/AppleCFString): The class behind a CFStringRef.  
* [AppleCFMutableData](https://github.com/UBogun/Xojo-iosLib/wiki/AppleCFMutableData): The mutable form of AppleCFData.  
* [AppleCFURL](https://github.com/UBogun/Xojo-iosLib/wiki/AppleCFURL): The CoreFoundation class for handling URLs.  