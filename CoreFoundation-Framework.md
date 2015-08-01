CoreFoundation contains basic iOS classes. Many objects can be replaced with their higher-level Foundation counterparts. CoreFoundation is part of the AppleSharedCore folder which means the classes are absolutely identical to the respective Mac OS X classes.  
_Please note you will find no respective classes in iOS. Foundation and CoreFoundation handle the methods via pointers only. I have built these classes as an analogy to UIKit and AppKit objects._   
  
Currently, many CFObject classes are only fragments. I built them mainly because they are required by some methods used by iOSLib.  
  
##Classes
* [AppleCFObject](https://github.com/UBogun/Xojo-iosLib/wiki/AppleCFObject): Base definitions for CoreFoundation and similar classes. Other CF classes inherit from CFObject.  

***  
* [AppleCFArray](https://github.com/UBogun/Xojo-iosLib/wiki/AppleCFArray): CoreFoundation class for immutable arrays.  
* [AppleCFBundle](https://github.com/UBogun/Xojo-iosLib/wiki/AppleCFBundle): Core Foundation representation of the app*s bundle, giving you access to included files and other frameworks.  
* [AppleCFData](https://github.com/UBogun/Xojo-iosLib/wiki/AppleCFData): A CoreFoundation class holding data in form of an immutable memory block.  
 * [AppleCFMutableData](https://github.com/UBogun/Xojo-iosLib/wiki/AppleCFMutableData): The mutable form of AppleCFData.  
* [AppleCFRunLoop](https://github.com/UBogun/Xojo-iosLib/wiki/AppleCFRunLoop): A CF class for controlling RunLoops like in threads and timers.  
* [AppleCFString](https://github.com/UBogun/Xojo-iosLib/wiki/AppleCFString): The class behind a CFStringRef.  
 
* [AppleCFURL](https://github.com/UBogun/Xojo-iosLib/wiki/AppleCFURL): The CoreFoundation class for handling URLs.  