iOSCOntrolExtension extends every iOSControl with some frequently used UIView methods and properties and gives access to the underlying UIView/iOSLibView class instance.

## Properties 
**Alpha** As Double: Sets the alpha value, that it, the transparency of the view. 0 is fully transparent and 1 fully opaque.  

**BackgroundColor** As Color: Sets the background color of the view. Only visible if it is not fully filled with opaque content.  
  
**ClipsToBounds** As Boolean: If true, the view's border clips the image. If false, it may overlap.  
  
**CoreAnimationLayer** As iOSLibCALayer (read-only): Shortcut to the _layer_ property of the view.  
   
**FittingSize** As Size (read-only): Returns the Size that the view needs for fully displaying its contents. See _SizeToFit_.   
  
**iOSLibView** As iOSLibView: Gives access to the _iOSLibView_ instance of the control.  
  
**Tintcolor** As Color: the first nondefault tint color value in the view's hierarchy, starzing with the view itself.  
  
## Methods
**AnimateBackgroundColor** (Newcolor As Color, _opt._ Seconds as double = 0.2, _opt._ Curve as ioslibview.UIVIewAnimationCurve = ioslibview.UIVIewAnimationCurve.EaseInEaseOut): Triggers a block animation for the backgroundcolor, in other words, transforms the backgroundcolor to Newcolor over a duration of _Seconds_.  
  
**AnimateSize** (Width As Double, Height As Double, _opt._ Seconds as double = 0.2, _opt._ Curve as ioslibview.UIVIewAnimationCurve = ioslibview.UIVIewAnimationCurve.EaseInEaseOut): Triggers a block animation for the Frame of the view.  
  
**AnimateTransform** (aTransform As CGAffineTransform, _opt._ Seconds as double = 0.2, _opt._ Curve as ioslibview.UIVIewAnimationCurve = ioslibview.UIVIewAnimationCurve.EaseInEaseOut): Triggers a block animation for the _Transform_ property of the View.  
  
**FadeIn** (_opt._ Seconds as double = 0.2, _opt._ Curve as ioslibview.UIVIewAnimationCurve = ioslibview.UIVIewAnimationCurve.EaseInEaseOut): Changes the _Alpha_ value of the view to 1 – makes it fully opaque – during a time period of _Seconds_.  
  
**FadeOut** (_opt._ Seconds as double = 0.2, _opt._ Curve as ioslibview.UIVIewAnimationCurve = ioslibview.UIVIewAnimationCurve.EaseInEaseOut): Changes the _Alpha_ value of the view to 0 – makes it fully transparent – during a time period of _Seconds_.  
  
**InvertTransformation()** Inverts the current _Transform_ property  of the view.  
  
**MoveTo** (X As Double, Y As Double, _opt._ Seconds as double = 0.2, _opt._ Curve as ioslibview.UIVIewAnimationCurve = ioslibview.UIVIewAnimationCurve.EaseInEaseOut): Smoothly moves the control via block animation to the new position.  
  
**Redraw**(): Lets the view recalculate its display immediately.  
  
**ResetTransformation** Sets the _Transform_ property to identity, which means, the view contents display is back to original.  
  
**Rotate** (Angle As Double): This methods name may be a bit misleading. A view has no rotation property. This method transforms the current _transform_ property with a rotation around _Angle_ Degrees. See _SetRotation_.  
  
**Scale** (XFactor As Double, _opt._ YFactor As Double = 0): Transforms the current _Transform_ property with a scale factor in x/y direction. If you supply no YFactor value (or 0), the content is scaled proportionally by XFactor. See _SetScale_. 
  
**SetRotation** (Angle As Double): In contrast to _Rotate_, the current _Transform_ value is disregarded and replaced by a _CGAffineTransform_ for just the rotation.  
  
**SetScale** (XFactor As Double, _opt._ YFactor As Double = 0): Like above, scales the content by setting up a _Transform_ Value for the scale factor(s).  
  
**SetTranslation** (DeltaX As Double, DeltaY As Double): Sets the _Transform_ property for a translation (an instance move) in DeltaX, DeltaY distance to the base values. See _Translate_   
  
**SizeToFit** Resizes the control to its minimum value with respect to its contents. Very useful for resizing buttons!  
  
**SpringAnimateBackgroundColor** (newcolor as color, Seconds as double = 0.2, curve as ioslibview.UIVIewAnimationCurve = ioslibview.uiviewanimationcurve.EaseInEaseOut, DampingRatio as Double = 1, Velocity As Double = 1): Performs a SpringAnimation on the _BackgroundColor_ property.  
  
**SpringAnimateSize** (width as Double, height as Double, Seconds as double = 0.2, curve as ioslibview.UIVIewAnimationCurve = ioslibview.uiviewanimationcurve.EaseInEaseOut, DampingRatio as Double = 1, Velocity As Double = 1): Performs a SpringAnimation on the control's _Bounds_.  
   
**SpringAnimateTransform** (aTransform as CGAffineTransform, Seconds as double = 0.2, curve as ioslibview.UIVIewAnimationCurve = ioslibview.uiviewanimationcurve.EaseInEaseOut, DampingRatio as Double = 1, Velocity As Double = 1): Performs a SpringAnimation on the _Transform_ property.  
  
**SpringMoveTo** (x as Double, y as Double, Seconds as double = 0.2, curve as ioslibview.UIVIewAnimationCurve = ioslibview.uiviewanimationcurve.EaseInEaseOut, DampingRatio as Double = 1, Velocity As Double = 1): Performs a Springanimation on the control's bounds – in other words, moves it.  
  
**Translate** (DeltaX As Double, DeltaY As Double): Transforms the _Transform_ property with a translation (move) in DeltaX, DeltaY distance.