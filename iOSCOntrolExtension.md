iOSCOntrolExtension extends every iOSControl with some frequently used UIView methods and properties and gives access to the underlying UIView/iOSLibView class instance.

## Properties 
**Alpha** As Double: Sets the alpha value, that it, the transparency of the view. 0 is fully transparent and 1 fully opaque.  

**BackgroundColor** As Color: Sets the background color of the view. Only visible if it is not fully filled with opaque content.  
  
**ClipsToBounds** As Boolean: If true, the view's border clips the image. If false, it may overlap.  
  
**FittingSize** As Size (read-only): Returns the Size that the view needs for fully displaying its contents. See _SizeToFit_.   

**Tintcolor** As Color: the first nondefault tint color value in the view's hierarchy, starzing with the view itself.  
  
## Methods
**AnimateBackgroundColor** (Newcolor As Color, _opt._ Seconds as double = 0.2, _opt._ Curve as ioslibview.UIVIewAnimationCurve = ioslibview.UIVIewAnimationCurve.EaseInEaseOut): Triggers a block animation for the backgroundcolor, in other words, transforms the backgroundcolor to Newcolor over a duration of _Seconds_.  
  
**AnimateSize** (Width As Double, Height As Double, _opt._ Seconds as double = 0.2, _opt._ Curve as ioslibview.UIVIewAnimationCurve = ioslibview.UIVIewAnimationCurve.EaseInEaseOut): Triggers a block animation for the Frame of the view.  
  
**AnimateTransform** (aTransform As CGAffineTransform, _opt._ Seconds as double = 0.2, _opt._ Curve as ioslibview.UIVIewAnimationCurve = ioslibview.UIVIewAnimationCurve.EaseInEaseOut): Triggers a block animation for the _Transform_ property of the View.  
  
**FadeIn** (_opt._ Seconds as double = 0.2, _opt._ Curve as ioslibview.UIVIewAnimationCurve = ioslibview.UIVIewAnimationCurve.EaseInEaseOut): Changes the _Alpha_ value of the view to 1 – makes it fully opaque – during a time period of _Seconds_.  
  
**FadeOut** (_opt._ Seconds as double = 0.2, _opt._ Curve as ioslibview.UIVIewAnimationCurve = ioslibview.UIVIewAnimationCurve.EaseInEaseOut): Changes the _Alpha_ value of the view to 0 – makes it fully transparent – during a time period of _Seconds_.  