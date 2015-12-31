**Native class: [AppleLabel](https://github.com/UBogun/Xojo-iosLib/wiki/AppleLabel)**  
**Inherits from:  [iOSLabel](http://developer.xojo.com/ioslabel)**  
  
iOSLabeliOSLibEnhanced is not a custom control, but a simple subclass of iOSLabel with additional inspector properties.  
In this class, like in the iOSLabelExtension module, you can address the additional features of AppleLabel with Xojo values and data types.    
  
 
## Inspector Properties
![Inspector properties](https://github.com/UBogun/Xojo-iosLib/blob/master/WikiImages/iOSLibLabeliOSLibEnhancedInspectorBehavior.png)  
_Inspector behavior properties of iOSLabeliOSLibEnhanced._  
  
## Properties
**Animating** As Boolean (read-only): True when the view plays an animation.  
  
**AnimationDuration** As Double: The amount of time in seconds it takes to go through one cycle of the images.  
  
**AnimationImages** As iOSImage(): An array of iOSImage objects to use for an animation. _Realized via methods_  
  
**AnimationRepeatCount** As Integer: The number of times to repeat the animation.  
  
**Highlighted** As Boolean: Determines whether the image is highlighted.  
  
**HighlightedAnimationImages** As iOSImage()s: An array of iOSImage objects to use for an animation when the control is in highlighted state.  _Realized via methods_    
  
**HighlightedImage** As iOSImage: The highlighted image displayed in the image view.  
  
**Image** As iOSImage: The image displayed in the image view.  

## Methods
**StartAnimating**(): Starts animating the images in the control with the first image.  
  
**StopAnimating**(): Stops animating the images in the control.  
  
## Events
All the events inherited from [iOSLibCanvas](https://github.com/UBogun/Xojo-iosLib/wiki/iOSLibCanvas) are available, with the exception of **Draw**.