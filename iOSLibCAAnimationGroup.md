**Inherits from [iOSLibCAAnimation](https://github.com/UBogun/iOSLib/wiki/iOSLibCAAnimation)**  
**Status: complete**  
**Memoryleak test: very tiny leak**
  
You use this implementation of CAAnimationGroup to group together single CAAnimations.  
_Please note the Events of the included animations will not fire but a single event for the group will._  

 
##Constructors  
**Constructor**(): Creates an empty CAaNimationGroup.
**Constructor** (ParamArray myAnimations as iosLibAnimation): Creates a new CAAnimationGroup and adds the ioslibCAAnimations you pass separated with commas to its _Animations_ property.  
 
## Properties
**Animations** As iOSLibArray of iOSCAAnimation: The animations that are included in this group.