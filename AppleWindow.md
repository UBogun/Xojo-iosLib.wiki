**Inherits from [AppleView](https://github.com/UBogun/Xojo-iosLib/wiki/AppleView)**  
**Memory leak check: not yet done.**  
**Status: completed.**

_This is an implementation of UIWindow, a UIView subclass that is the basic view subclass behind all your views. Unless your app can display content on an external device screen, an app has only one window.  
UIWindow is the place to catch keyboard display events. The related events carry a custom iOSLibKeyboardEventDictionary subclass of AppleDictionary to read the properties easily._  
    
> **The events of UIView are not available here, you will usually use this class derived from the UIWindow that was already created by the IDE for you.**  
  
## General information
[UIVIew Basics](https://github.com/UBogun/Xojo-iosLib/wiki/UIView-Basics)
  

## Xojo integration
Although AppleWindow is an [AppleView subclass](https://github.com/UBogun/Xojo-iosLib/wiki/AppleView), you will usually not address its vies parameters for screen handling directly. Therefore there is no Xojo control.  
To make use of AppleWindow's features, create an object somewhere in your app  
`myWindow = self.view.window  `
and tweak the event handlers to your own methods or create a subclass that handles the events. In the first case, don’t forget to remove the handlers on app quit.    
  
## Constructor
**Constructor** (Frame As FoundationFramework.NSRect): Pass the bounds of an additional Screen to create a window for it.  
  
## Properties
**KeyWindow** As Boolean: Whether the window is the key window for the application.  
  
**RootViewController** As AppleViewController: The root view controller for the window.  
  
**Screen** As AppleScreen: The screen on which the window is currently displayed.  
  
**WindowLevel** As Double: The window level. Refer to the three UIWindowLevel class constants for typical values.  
  
### UIWindowLevel Constants
Name | value
-----|------
UIWindowLevelNormal|0.0
UIWindowLevelAlert|2000.0
UIWindowLevelStatusBar|1000.0
