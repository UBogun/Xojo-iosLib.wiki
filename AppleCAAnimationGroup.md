**Inherits from [AppleCAAnimation](https://github.com/UBogun/iOSLib/wiki/AppleCAAnimation)**  
**Status: complete**  
**Memoryleak test: very tiny leak**
  
You use this implementation of CAAnimationGroup to group together single CAAnimations.  
_Please note the Events of the included animations will not fire but a single event for the group will._  

 
##Constructors  
**Constructor**(): Creates an empty CAAnimationGroup.
**Constructor** (ParamArray myAnimations as AppleCAAnimation): Creates a new CAAnimationGroup and adds the CAAnimations you pass separated with commas to its _Animations_ property.  
 
## Properties
**Animations** As AppleArray of AppleCAAnimation: The animations that are included in this group.