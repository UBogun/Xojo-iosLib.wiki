**Inherits from [AppleObject](https://github.com/UBogun/Xojo-iosLib/wiki/AppleObject)**  
**Memory leak check: not yet done**  
**Status: complete**, the notification not implemented because you will use it usually on a different place. The notification constant is included.  

_This is an implementation of NSBundle, the iOS native class for localizing code and ressources available to your app.  
AppleBundle is not interchangeable with AppleCFBundle_  
 
## General information
It is not necessary to get the bundle four your app via one of the constructor methods. The _MainBundle_ shared property represents it already.  

## Constructors
**Constructor** (Path as CFStringRef): Returns the bundle for the path to a directory. This must be a full pathname for a directory; if it contains any symbolic links, they must be resolvable.  
  
**Constructor** (URL as AppleURL): Returns an NSBundle object initialized to correspond to the specified file URL. This must be a full URL for a directory; if it contains any symbolic links, they must be resolvable.  
  

  