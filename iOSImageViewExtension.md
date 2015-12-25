iOSImageViewExtension extends every iOSImageView with UIImageView methods and properties and gives access to the underlying UIImageView/AppleImageView class instance.  
    
## General information
Definitions of enumerations, explanations of animations, other methods and properties are available under [UIView Basics](https://github.com/UBogun/Xojo-iosLib/wiki/UIView-Basics) and the subsections listed there.  
UIImageView has no custom events. In most cases the use of this extnesion module will serve you better than the custom [iOSLibImageView(https://github.com/UBogun/Xojo-iosLib/wiki/iOSLibImageView) control which basically only features man of the properties as inspector properties, but has no greater benefits of use.   
  
## Properties 
> Being a module, the properties are only "virtual" properties being realized via methods, which means you cannot view them in debugger. You can if you copy the _View_ As _AppleImageView_ representation before returning to the debugger.  
  
**Alpha**