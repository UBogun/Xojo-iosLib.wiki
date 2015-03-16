**Inherits from [iOSLibResponder](https://github.com/UBogun/Xojo-iosLib/wiki/iOSLibResponder)**  
**Memory leak check: slight leak. For 10 mio creations, about 20 MB of RAM stay uncleared.**  
**Status: incomplete**

This is an implementation of UIView, a base class for most of the visible objects on an iOS screen. UIVIew is in itself a layer ou can use for displaying content but also a frame for stacked image layers. _I would highly recommend to read Apple's docs on UIView because it can give you access to not only a lot of GPU-based animation features but also can be a very efficient performance booster. If you install a layer with a frame image for example, there is no need to redraw it in a Canvas each time the paint event is called. Instead, UIView just copies the content and mixes it with other layers for the final representation._

## Constructor
**Constructor** (aFrame AS NSRect): Creates a View with the passed dimensions.  
  
## Properties
**Alpha** As Double: The alpha value / transparency of the object, wie 0 being fully transparent and 1 being fully opaque.  
  
**AutoResizesSubviews** As Boolean: If True, the view resizes its sublayers when its bounds change. Default is True.  
  
**AutoResizingMask** As iOSLibAutoreszingMask: The AutoresizingMask determines how a view changes its bounds when its superview’s bound change.  
  
**BackgroundColor** As iOSLibColor: The BackgroundColor of the view if it is not filled completely with opaque image data.  
  
**Bounds** As NSRect: The bounds are clipping frame limits for the view's content. Resizing the bounds can scale the contents if _ContentMode_ ist set to some fill or fit value or clip the content's borders if not.  
  
**Center** As NSPoint: A normalized point that defines the center on which image manipulations or _Transform_ changes are centered. Normalized means the value is between (0,0) and (1,1) with a default of (0.5,0.5).  
  
**ClearsContextBeforeDrawing** As Boolean: If True, the view's content is cleared before redrawing it. Setting this property to False may speed up performance but cause redraw errors.  
  
**ClipsToBounds** As Boolean: If True, the contents will not overlap the view's bounds.  
  
**ContentMode** As UIViewContentMode: Exactly the same as the Xojo contentmode property but with the addition of a _Redraw_ value that causes the view to call the Invalid (_setNeedsDisplay_) method when its bounds change.  
  
**ExclusiveTouch** As Boolean:  If True, touch events received by the object will not be forwarded further down the event chain.  
  
**Frame** As NSRect: The outer dimensions of the object.  
  
**Hidden** As Boolean: If True, the receiver is hidden and disabled.  
  
**LayerClass** As Ptr: A Ptr to the class of the used CALayer.  
  
**LayerClassName** As CString (read-only): The name of the LayerClass.  
  
**Mask** As iOSLibView: A optional view that is used for masking out content.  
  
**MultipleTouchEnabled** As Boolean: If True, the object receives all touch events of a multipleTouch. Otherwiese it gets only the first event. Default is False.  
  
**Opaque** As Boolean: If your view uses no transparency or mask, you can set this property to True to speed up drawing.  
  
**SizeThatFits** As NSSize (read-only): The calculated size that is needed to display the full content of the view.  See _SizeToFit._  
  
**SuperView** As iOSLibView (read-only): The object's superview if it has one. You attach a view to another by using one of the _addSubview_ methods.  
  
**Tag** As Integer: An optional identifier you can use to easily find a view. See _ViewWithTag_ method.  
  
**TintAdjustmentMode** As UIVIewTintAdjustmentmode: Lets you change between no, always and automatic dimming of the tintColor if the view is deactivated.  
  
**TintColor** As iOSLibColor: Exactly that.  
  
**Transform** As CGAffineTransform: A CGAffineTransform is a transformation matrix that is used to calculate the visual appaerance of a view's content. When you assign a CGAffineTransform that is not CGAffineTransformidentity, the system uses this structure to add rotation, scale and other calculations before the view is displayed. Check out the _iOSControExtension_ convenience methods and the CoreGraphicsLib framework module (in the latter case the methods starting with "CGAffineTransform") for hints on its use.  
  
**UserInteractionEnabled** As Boolean: If True, lets the object react to touch events. During an animation this value is disregarded. See the _AnimationOptions_ description in the _Animate_ methods.  
  
## Methods
### Important: Note on block animations
_All Animate… and TransitionWith… Methods are just examples for what can be done. Plase note that the animation and transition methods in itself are **class methods**. I only implemented them to work like instance methods which will mostly be the wanted thing. But you can implement your own animationblocks in which you assign properties to every view instance you like and have them perform together in only one method call._  
  
**AddSubview** (aView As iOSLibView): Adds a view layer to the view (on the deepest layer, which means, behind other existing subviews.  
  
**AnimateAlpha** (Alpha as Double, Options as iOSlibViewAnimationOption, _opt._ Seconds as Double = 0.2, _opt._ Curve as UIVIewAnimationCurve = uiviewanimationcurve.EaseInEaseOut,_opt._ Delay as double = 0): Animates the alpha value with a duration of _Seconds_, a chosen UIViewAnimationCurve and after a delay of _Delay_ seconds. Uses a block animation for this, enabling you to catch the _AnimationFinished_ Event.  
  
_The following methods follow the same scheme and are all block animation implementations:_  
**AnimateBounds** (NewBounds as NSRect, Options as ioslibViewAnimationOption, Seconds as Double = 0.2, Curve as UIVIewAnimationCurve = UIViewAnimationCurve.EaseInEaseOut, delay as double = 0): Block animation for the view's _Bounds_.  
**AnimateCenter** (NewCenter as NSPoint, Options as ioslibViewAnimationOption, Seconds as Double = 0.2, Curve as UIVIewAnimationCurve = UIViewAnimationCurve.EaseInEaseOut, delay as double = 0): Block animation for the view's _Center_.  
**AnimateColor** (NewColor as iOSLibColor, Options as ioslibViewAnimationOption, Seconds as Double = 0.2, Curve as UIVIewAnimationCurve = UIViewAnimationCurve.EaseInEaseOut, delay as double = 0): Block animation for the view's _Backgroundcolor_.  
**AnimateFrame** (NewFrame as NSRect, Options as ioslibViewAnimationOption, Seconds as Double = 0.2, Curve as UIVIewAnimationCurve = UIViewAnimationCurve.EaseInEaseOut, delay as double = 0): Block animation for the view's _Frame_.  
**AnimateTransform** (NewTransform as CGAffineTransform, Options as ioslibViewAnimationOption, Seconds as Double = 0.2, Curve as UIVIewAnimationCurve = UIViewAnimationCurve.EaseInEaseOut, delay as double = 0): Block animation for the view's _Transform_.