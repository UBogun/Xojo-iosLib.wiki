**Native class: [AppleView](https://github.com/UBogun/Xojo-iosLib/wiki/AppleView)**  

iOSLibCanvas is the custom control of iOSLib containing an AppleView as object. You should use it whenever you need a Canvas with all available events – in most cases, using the Xojo canvas and employing the iOSControlExtension module will do perfectly fine.  
Like all iOSLib custom controls, the control is a wrapper that contains the view and performs translations between Xojo and iOS classes / data types transparently whereever possible.  
Like all iOSLib custom controls, if you want to attain maximum performance, you can always address the iOSClass itself via the Controls **ID** object. The _ID_ object is always the View subclass itself, in this case AppleView. The iOS class expects Apple native objects and data types of course. You can always use the included translation methods to bridge from Xojo types and classes to iOS.  
  
    
## General information
[UIVIew Basics](https://github.com/UBogun/Xojo-iosLib/wiki/UIView-Basics)
  
## Inspector Properties
![Inspector properties](https://github.com/UBogun/Xojo-iosLib/blob/master/WikiImages/iOSLibCanvasInspectorBehavior.png)  
_Inspector behavior properties of iOSLibCanvas_  
  

## Properties
_AppleView properties not listed here can be accessed via the **ID** object of the custom control_  
  
**Alpha** As Double: The alpha value / transparency of the object, with 0 being fully transparent and 1 being fully opaque.  
  
**AutoResizesSubviews** As Boolean: If True, the view resizes its sublayers when its bounds change. Default is True.  
  
**AutoResizingMask** As [AppleAutoResizingMask](https://github.com/UBogun/Xojo-iosLib/wiki/AppleAutoResizingMask): The AutoresizingMask determines how a view changes its bounds when its superview’s bound change.  
  
**BackgroundColor** As Color: The BackgroundColor of the view if it is not filled completely with opaque image data.  
  
**Bounds** As Xojo.Core.Rect: The bounds are clipping frame limits for the view's content. Resizing the bounds can scale the contents if _ContentMode_ ist set to some fill or fit value or clip the content's borders if not.  
  
**CanBecomeFocused** As Boolean (read-only): Asks the view whether it is currently capable of being focused. (read-only) _Available since iOS 9.0._  
  
**Center** As Xojo.Core.Point: A normalized point that defines the center on which image manipulations or _Transform_ changes are centered. Normalized means the value is between (0,0) and (1,1) with a default of (0.5,0.5).  
  
**ClearsContextBeforeDrawing** As Boolean: If True, the view's content is cleared before redrawing it. Setting this property to False may speed up performance but cause redraw errors.  
  
**ClipsToBounds** As Boolean: If True, the contents will not overlap the view's bounds.  
  
**ContentMode** As AppleView.UIViewContentMode: Exactly the same as the Xojo contentmode property but with the addition of a _Redraw_ value that causes the view to call the Invalid (_setNeedsDisplay_) method when its bounds change.  
  
**ContentscaleFactor** As Double: The scale factor applied to the view. Typical values are 1 for non-Retina, 2 for Retina and 3 for Ultra Retina like iPhone 6.  
  
**ExclusiveTouch** As Boolean:  If True, touch events received by the object will not be forwarded further down the event chain.  
  
**Focused** As Boolean: A Boolean value that indicates whether the item is currently focused. Available since iOS 9.0. The setter emulates a focus catch (Focused itself is a read-only property).  
  
**Frame** As Xojo.Core.Rect: The outer dimensions of the object.  
  
**HasAmbiguousLayout** As Boolean (read-only): very helpful property for debugging your view layouts. Returns True if the constraints attached are conflicting or incomplete. see _ExerciseAmbiguityInLayout_ method.
  
**Height** As Double: A shortcut to _Frame.Size_.Height_ resp. _Bounds.Height._   
  
**Hidden** As Boolean: If True, the receiver is hidden and disabled.  
  
**ID** As AppleView (read-only): The view object itself. Use it for fast access or for features not implemented in the custom control.  
  
**LayoutMargins** As UIEdgeInsets: The distance from the edge of the view to its subviews.  
  
**Left** As Double: Shortcut for _Frame.Origin.x._  
  
**Mask** As AppleView: A optional view that is used for masking out content.  
  
**MultipleTouchEnabled** As Boolean: If True, the object receives all touch events of a multipleTouch. Otherwise it gets only the first event. Default is False.  
  
**Opaque** As Boolean: If your view uses no transparency or mask, you can set this property to True to speed up drawing.  
  
**PreservesSuperviewLayoutMargins** As Boolean: If True, the superview's margins are also considered when laying out content.  
  
**SizeThatFits** As Xojo.Core.Size (read-only): The calculated size that is needed to display the full content of the view.  See _SizeToFit._  
  
**SuperView** As AppleView (read-only): The object's superview if it has one. You attach a view to another by using one of the _addSubview_ methods.  
  
**Tag** As Integer: An optional identifier you can use to easily find a view. See _ViewWithTag_ method.  
  
**TintAdjustmentMode** As AppleView.UIVIewTintAdjustmentmode: Lets you change between no, always and automatic dimming of the tintColor if the view is deactivated.  
  
**TintColor** As Color: Exactly that.  
  
**Top** As Double: Shortcut for _Frame.Origin.Y._  
  
**Transform** As CGAffineTransform: A CGAffineTransform is a transformation matrix that is used to calculate the visual appaerance of a view's content. When you assign a CGAffineTransform that is not CGAffineTransformidentity, the system uses this structure to add rotation, scale and other calculations before the view is displayed. Check out the _iOSControExtension_ convenience methods and the CoreGraphicsLib framework module (in the latter case the methods starting with "CGAffineTransform") for hints on its use.  

**TranslatesAutoresizingMaskIntoConstraints** As Boolean: If you set this property to True, the AutoresizingMask is analyzed by the object and constraints built from it and added to the AppleView.  
  
**UserInteractionEnabled** As Boolean: If True, lets the object react to touch events. During an animation this value is disregarded. See the _AnimationOptions_ description in the _Animate_ methods.  
  
**Width** As Double: A Shortcut for _Frame.Size.Width._  
  
**Window** As AppleWindow (read-only): The view’s window object, or nil if it has none.  
  
## Methods
### Important: Note on block animations
_All Animate… and TransitionWith… Methods are just examples for what can be done. Plase note that the animation and transition methods in itself are **class methods**. I only implemented them to work like instance methods which will mostly be the wanted thing. But you can implement your own animationblocks in which you assign properties to every view instance you like and have them perform together in only one method call._  
  
**AddGestureRecognizer** (Recognizer As AppleGestureRecognizer): Allows you to add a GestureRecognizer to the _GestureRecognizers_ property.  
  
**AddSubview** (aView As AppleView): Adds a view layer to the view (on the deepest layer, which means, behind other existing subviews).  
  
**AnimateAlpha** (Alpha as Double, Options as AppleViewAnimationOption, _opt._ Seconds as Double = 0.2, _opt._ Curve as AppleView.UIVIewAnimationCurve = uiviewanimationcurve.EaseInEaseOut,_opt._ Delay as double = 0, completion as appleblock = nil): Animates the alpha value with a duration of _Seconds_, a chosen UIViewAnimationCurve and after a delay of _Delay_ seconds. Uses a block animation for this, enabling you to catch the _AnimationFinished_ Event or perform different things by passing a custom completion block.  
  
_The following methods follow the same scheme and are all block animation implementations:_  
**AnimateBounds** (NewBounds as Xojo.Core.Rect, Options as [AppleViewAnimationOption](https://github.com/UBogun/Xojo-iosLib/wiki/AppleViewAnimationOption), Seconds as Double = 0.2, Curve as UIVIewAnimationCurve = UIViewAnimationCurve.EaseInEaseOut, delay as double = 0, completion as appleblock = nil): Block animation for the view's _Bounds_.  
**AnimateCenter** (NewCenter as xojo.core.point, Options as [AppleViewAnimationOption](https://github.com/UBogun/Xojo-iosLib/wiki/AppleView AnimationOption), Seconds as Double = 0.2, Curve as UIVIewAnimationCurve = UIViewAnimationCurve.EaseInEaseOut, delay as double = 0, completion as appleblock = nil): Block animation for the view's _Center_.  
**AnimateColor** (NewColor as Color, Options as [AppleViewAnimationOption](https://github.com/UBogun/Xojo-iosLib/wiki/AppleView AnimationOption), Seconds as Double = 0.2, Curve as UIVIewAnimationCurve = UIViewAnimationCurve.EaseInEaseOut, delay as double = 0, completion as appleblock = nil): Block animation for the view's _Backgroundcolor_.  
**AnimateFrame** (NewFrame as xojo.core.rect, Options as [AppleViewAnimationOption](https://github.com/UBogun/Xojo-iosLib/wiki/AppleViewAnimationOption), Seconds as Double = 0.2, Curve as UIVIewAnimationCurve = UIViewAnimationCurve.EaseInEaseOut, delay as double = 0, completion as appleblock = nil): Block animation for the view's _Frame_.  
**AnimateTransform** (NewTransform as CGAffineTransform, Options as [AppleViewAnimationOption](https://github.com/UBogun/Xojo-iosLib/wiki/AppleView AnimationOption), Seconds as Double = 0.2, Curve as UIVIewAnimationCurve = UIViewAnimationCurve.EaseInEaseOut, delay as double = 0, completion as appleblock = nil): Block animation for the view's _Transform_.   
_For fully customized animations, create an own AppleBlock that modifies the properties of your desires views and pass it to the method_  
**AnimateBlock** (ChangeBlock as AppleBlock, options as AppleViewAnimationOption, Seconds as Double = 0.2, Curve as appleview.UIVIewAnimationCurve = appleview.uiviewanimationcurve.EaseInEaseOut, delay as double = 0, completion as appleblock = nil, completion as appleblock = nil): Starts a custom method from a block which you can use to change different properties of views using the specified duration, delay, options, and completion handler. _Please note the animate block methods run on a class method, so you are not limited to the properties of the current view inside the changeblock method._  
  
**BringSubviewToFront** (aView as AppleView): brings the subview to the furthermost layer of the view hierarchy.  
  
**CombineTransformations** (Transform1 as CGAffineTransform, Transform2 as CGAffineTransform): Sets the _Transform_ property to the concatenation of both supplied CGAffineTransforms.  
  
**ConvertPointfromView** (aPoint As Xojo.Core.Point, aView As AppleView) As Xojo.Core.Point: Converts a Point from the coodinate system of aView to the coordinate system of the current AppleView.  The same, just vice versa, is  
**ConvertPointfromView** (aPoint As Xojo.Core.Point, aView As AppleView) As Xojo.Core.Point  
  
**ConvertRectfromView** (aRect As Xojo.Core.Rect, aView As AppleView) As Xojo.Core.Rect: This is the same as above, just for NSRects. And there is Also the counterpart  
**ConvertRecttoView** (aRect As Xojo.Core.Rect, aView As AppleView) As Xojo.Core.Rect  

**Copy**() As AppleView: Returns a copy of the current view.  
  
**DrawViewHierarchy** (ARect as Xojo.Core.Rect, AfterScreenUpdates) As Boolean: Renders a snapshot of the complete view hierarchy 8or a part of it) as visible onscreen into the current context. Returns Success. Pass _Bounds_ for a fullsize capture.   
  
**EndEditing** (optional _enforce_ As Boolean): Causes the view (or one of its embedded text fields) to resign the first responder status. If enforced, regardless of what the view currently is doing.  
  
**ExchangeSubviews** (Index1 As Integer, Index2 As Integer): Swaps the subviews at view hierarchy position index1 with that from index2.  

**ExerciseAmbiguityInLayout**(): If your object has an ambigous layout (see respective property), this method call changes the conflicting constraints so you can easily see where the constraint problems are. Very useful for debugging.  
  
**GestureRecognizers()** As AppleGestureRecognizers: An array of the AppleGestureRecognizers attached to this view.  
   
**HitTest** (Point as xojo.core.point, anEvent As AppleNSEvent = nil) As AppleView: Checks to see if point is contained in a subview of the view and returns the furthest descendant of the view that fulfills this query. If you do not check from inside a touch or similar event, pass NIL as anEvent. See also _PointInside_    
  
**InsertSubviewAbove** (aView as AppleView, aboveView as AppleView): Inserts aView above the view hierarchy position of aboveView.  
  
**InsertSubviewAtIndex** (aView as AppleView, Index as integer): Inserts aView into view hierarchy position Index.  

**InsertSubviewBelow** (aView as AppleView, BelowView as AppleView): Inserts aView below the view hierarchy position of BelowView.  
  
**Invalidate()**: The equivalent of a Xojo invalidate method call.  
**Invalidate(Rect as Xojo.Core.Rect)**: Like above, but only for a certain rectangle.   
  
**InvalidateLayout**(): Invalidates the current layout of the receiver and triggers a layout update during the next update cycle.

**InvertTransform**(): Performs a CGAffineTransformationInvert call on _Transform_, in other words, inverts it.  
  
**IsDescendantOfView** (aView As AppleView) as Boolean (read-only): Returns True if the object is a subview of aView.
 
**PointInside** (Point as Xojo.Core.Point, anEvent As AppleNSEvent = nil) As Boolean: Checks to see if point is contained in a subview of the view. If you do not check from inside a touch or similar event, pass NIL as anEvent. See also _HitTest_   
  
**Refresh**(): Lays out the subviews immediately.
  
**RefreshFocus**(): Tells the focus engine to force a focus update immediately. _Available since iOS 9.1._  
  
**RemoveFromSuperview**(): Removes the view from its superview. If it is not held by another owner (or is treated with a _Retain_ call), it will go out of scope. 
  
**RemoveGestureRecognizer** (Recognizer As AppleGestureRecognizer): Allows you to remove a GestureRecognizer from the _GestureRecognizers_ property.  

**ResetTransform**(): Resets the _Transform_ property (sets it to CGAffineTransform.Identity).  
  
**Rotate** (Degrees As Double): Performs a CGAffineTransformRotate method call on _Transform_. _Please note this method expects the angle in degrees. If you prefer to use radians, use the **MathExtension.RadianToDegree** method on a Double._  
  
**Scale** (Xfactor as Double, _opt._ YFactor as Double = 0): Performs a CGAffineTransformScale method call on _Transform_. If YFactor is 0, uses XFactor for both dimensions, in other words, scales proportionally.  
  
**SendSubviewToBack** (Aview As AppleView): Sends aView straight down the view hierarchy.  
  
**SetRotation** (Degrees As Double): Performs a CGAffineMakeRotate method call on _Transform_. _Please note this method expects the angle in degrees. If you prefer to use radians, use the **MathExtension.RadianToDegree** method on a Double._  
_All 3 following Set… methods are similar. The difference between the _Rotate, Scale_ etc. calls is these methods do not modify the existing _Transform_ property but overwrite it with a new one.  
  
**SetScale** (Xfactor as Double, _opt._ YFactor as Double = 0): See _Scale_ and the sentence above.  
  
**SetTranslation** (DeltaX as Double, DeltaY as Double): Moves the visual representation of the view by adding a CGAffineTransform. See _Translate_.  
  
**SizeThatFits** (aSize as FoundationFramework.NSSize) As FoundationFramework.NSSize: Asks the view to calculate and return the size that best fits the specified size.  
  
**SizeToFIt**(): Modifies the frame of the view to display its contents fully. Very useful for localized buttons!  
  
**Snapshot** (_opt._ AfterUpdate As Boolean = False) As AppleView: Creates a snapshot of the current visual appearance of the view. If AfterUpdate is true, does so after the next redraw to make sure to capture recent changes to it.  

**SpringAnimate_XXX**: _The SpringAnimate methods are all block animation methods like the Animate_XXX methods, with the exception that the animation is performed with a timing curve like a physical spring. For this effect, the SpringAnimate methods expect two additional (optional) Double values: **Velocity** and **DampingRatio**. A velocity value of 1 corresponds to the animation distance traveled in 1 second. A DampingRatio of 1 creates a smooth damping effect. If you want the values to bounce more, reduce it. Be aware that a high Velocity with a low DampingRatio will shoot the animation over the defined bounds._  
The Springanimation methods are:  
**SpringAnimateAlpha** (Newalpha as Double, options as AppleView AnimationOption, DampingRatio As Double = 1, Velocity As Double = 0.5, Seconds as Double = 0.2, Curve as UIVIewAnimationCurve = uiviewanimationcurve.EaseInEaseOut, delay as double = 0, completion as appleBlock = nil): Animates the Alpha value.  
**SpringAnimateBounds** (NewBounds As xojo.core.rect, options as AppleView AnimationOption, DampingRatio As Double = 1, Velocity As Double = 0.5, Seconds as Double = 0.2, Curve as UIVIewAnimationCurve = uiviewanimationcurve.EaseInEaseOut, delay as double = 0, completion as appleBlock = nil): Animates the bounds.  
**SpringAnimateCenter** (NewCenter As Xojo.Core.Point, options as AppleView AnimationOption, DampingRatio As Double = 1, Velocity As Double = 0.5, Seconds as Double = 0.2, Curve as UIVIewAnimationCurve = uiviewanimationcurve.EaseInEaseOut, delay as double = 0, completion as appleBlock = nil): Animates the _Center_ property.  
**SpringAnimateColor** (NewColor As Color, options as AppleView AnimationOption, DampingRatio As Double = 1, Velocity As Double = 0.5, Seconds as Double = 0.2, Curve as UIVIewAnimationCurve = uiviewanimationcurve.EaseInEaseOut, delay as double = 0, completion as appleBlock = nil): Animates the BackgroundColor.  
**SpringAnimateFrame** (NewFrame As Xojo.Core.Rect, options as AppleView AnimationOption, DampingRatio As Double = 1, Velocity As Double = 0.5, Seconds as Double = 0.2, Curve as UIVIewAnimationCurve = uiviewanimationcurve.EaseInEaseOut, delay as double = 0, completion as appleBlock = nil): Animates the view's frame.  
**SpringAnimateTransform** (NewTransform As CGAffineTransform, options as AppleView AnimationOption, DampingRatio As Double = 1, Velocity As Double = 0.5, Seconds as Double = 0.2, Curve as UIVIewAnimationCurve = uiviewanimationcurve.EaseInEaseOut, delay as double = 0, completion as appleBlock = nil): Animates the _Transform_ property.  
_Like with the Animate block methods, you can define a fully customized method and send it as a block to_  
**SpringAnimateBlock** (Changeblock As Appleblock, options as AppleView AnimationOption, DampingRatio As Double = 1, Velocity As Double = 0.5, Seconds as Double = 0.2, Curve as UIVIewAnimationCurve = uiviewanimationcurve.EaseInEaseOut, delay as double = 0, completion as appleBlock = nil): Performs a spring animation on a custom block that runs on class level, so it can change the animatable properties of several views at once.  
  
**Subviews**() As AppleView: The control’s immediate subviews. Use _Addsubview_ and _RemoveSubview_ to modify.  
  
**toImage**() As iOSImage: Returns the current look of the Canvas as image.  
  
**Transition** (Transition as UIViewAnimationTransition, options as AppleViewAnimationOption, Seconds as Double = 0.2, Curve as UIVIewAnimationCurve = uiviewanimationcurve.EaseInEaseOut)
**TransitionWithAlpha** (NewAlpha as Double, Transition as UIViewAnimationTransition, Options as [AppleView AnimationOption](https://github.com/UBogun/Xojo-iosLib/wiki/AppleView AnimationOption), Seconds as Double = 0.2, Curve as UIVIewAnimationCurve = uiviewanimationcurve.EaseInEaseOut): This, like all the _TransitionWith_ methods, is a function very similar to the _Animate…_ methods. They all use a block animation too and the passed properties are almost identical. The differences are:
* You can use one of the _UIViewAnimationTransition_ enumeration values to make the view flip from one side to the other or use a curl up/down effect on it.
* There is no Delay value, therefore the animation starts instantaneously.  

Please refer to the _Animate_ methods for a description.  
The other TransitionWith methods are:  
**TransitionWithBounds** (newBounds as xojo.core.rect, transition as uiviewanimationtransition, options as [AppleView AnimationOption](https://github.com/UBogun/Xojo-iosLib/wiki/AppleView AnimationOption), Seconds as Double = 0.2, Curve as UIVIewAnimationCurve = uiviewanimationcurve.EaseInEaseOut): Bounds animation with transition.  
**TransitionWithCenter** (NewCenter as xojo.core.point, Transition as UIViewAnimationTransition, options as [AppleView AnimationOption](https://github.com/UBogun/Xojo-iosLib/wiki/AppleView AnimationOption), Seconds as Double = 0.2, Curve as UIVIewAnimationCurve = uiviewanimationcurve.EaseInEaseOut): Center animation.  
**TransitionWithColor** (newColor as Color, Transition As UIViewAnimationTransition, options as [AppleView AnimationOption](https://github.com/UBogun/Xojo-iosLib/wiki/AppleView AnimationOption), Seconds as Double = 0.2, Curve as UIVIewAnimationCurve = uiviewanimationcurve.EaseInEaseOut): Backgroundcolor animation.  
**TransitionWithFrame** (newFrame as xojo.core.rect, Transition as uiviewanimationtransition, options as [AppleView AnimationOption](https://github.com/UBogun/Xojo-iosLib/wiki/AppleView AnimationOption), Seconds as Double = 0.2, Curve as UIVIewAnimationCurve = uiviewanimationcurve.EaseInEaseOut): Frame animation.  
**TransitionWithTransform** (NewTransform as CGAffineTransform, Transition as uiviewanimationtransition, options as [AppleView AnimationOption](https://github.com/UBogun/Xojo-iosLib/wiki/AppleView AnimationOption), Seconds as Double = 0.2, Curve as UIVIewAnimationCurve = uiviewanimationcurve.EaseInEaseOut): Transform animation.  
  
**Translate** (DeltaX as Double, DeltaY as Double): Performs a CGAffineTransformTranslate operation on _Transform_, in other words, moves the visual appearance.  

**InvalidateFocus()**: Submits a request to the focus engine for a focus update in this environment. _Available since iOS 9.1._   
      
**ViewTransition** (fromview as appleview, toView as Appleview, Transition as appleview.UIViewAnimationTransition, options as AppleViewAnimationOption, Seconds as Double = 0.2, Curve as appleview.UIVIewAnimationCurve = appleview.uiviewanimationcurve.EaseInEaseOut, completion as appleblock = nil): Performs a transition between two views on their superview.  
  
**ViewWithTag** (Tag As Integer) As AppleView: Returns the view you tagged with the matching _Tag_ property value.  

## Shared Properties
**EnableAnimations** As Boolean: If Set to False, following block animations will not be animated anymore.  
  
**InheritedAnimationDuration** As Double: The inherited duration of the current animation. Only works within UIView animation blocks. (read-ony). _Available since iOS 9.0._  
  
**RequiresConstraintBasedLayout** As Boolean (read-only): True if the object must be child of a ViewController/Window using constaint based layout to function properly.  
  
  
## Events
_It may be difficult to catch an event from a programmatical instantiated Xojo view. For this purpose, the AppleViewControl class exists that is a custom control view implementation you can use in conjunction with its (still to add) convenience method and its *ViewObject* property to catch events forwarded from the view._  
To give you a full overview, AppleResponder event definitions have been included in this list too:  
  
**AnimationFinished** (completion as Boolean): Fires when a blockanimation method finishes.  
  
**DidAddSubView** (View As AppleView): Fires when a subview was added to the view, returning the new subview.  
  
**DidMoveToSuperview**(): The view was attached to its superview. This is a good place for initializations that need information about the view's frame because in the open event this property is not yet defined.  
  
**DidMoveToWindow**(): Another option for initialization, making it clearer that the view was attached to a new UIWindow/iOSView instead of just to some view that may not be visible or attached anywhere.  
  
**DrawRect** (Rect As NSRect): The view is about to draw a portion of itself. Unlike in Xojo, you do not get the GraphicsContext delivered from this event. To perfom your own drawings, start with `dim context as AppleCGContext = AppleCGContext.CurrentContext` and perform your drawing routines on this object.
  
**EstimatedPropertiesUpdated** (Touchset As AppleSet): Fires when the estimated properties of a touch event change, which means the force of a touch event. _Available since iOS 9.1._   
  
**LayoutSubviews**(): The view is about to send layout orders to its subviews. This usually happens after a view resize, so here's a good place to react on device orientation changes and the like.   
  
**MotionBegan** (type as AppleNSEvent.UIEventSubtype, anEvent as AppleNSEvent): (An Event of the AppleResponder class): Some kind of device motion was started. You can get information about it by examining the Event properties.  
  
**MotionCancelled** (type as AppleNSEvent.UIEventSubtype, anEvent as AppleNSEvent): (An Event of the AppleResponder class): Some kind of device motion was cancelled. You can get information about it by examining the Event properties.    
  
**MotionEnded** (type as AppleNSEvent.UIEventSubtype, anEvent as AppleNSEvent): (An Event of the AppleResponder class): Some kind of device motion was finished. You can get information about it by examining the Event properties.    
  
**PressesBeganwithEvent** (Touchset As AppleSet, anEvent as ApplePressesEvent): Fires when a physical button is pressed in the associated view. _Available since iOS 9._ 
  
**PressesCancelledwithEvent** (Touchset As AppleSet, anEvent as ApplePressesEvent): Fires when a system event cancels a press event. _Available since iOS 9._   

**PressesChangedwithEvent** (Touchset As AppleSet, anEvent as ApplePressesEvent): Fires when the force of a press changed. _Available since iOS 9._      
  
**PressesEndedwithEvent** (Touchset As AppleSet, anEvent as ApplePressesEvent): Fires when a press event has finished.  _Available since iOS 9._   
  
**TintColorDidChange**(): Fires when the tintcolor changed.  
  
**TraitCollectionDidChange** (PreviousCollection As AppleTraitCollection): Fires when the trait collection has changed, like when the device orientation changed.  
  
**TouchesBegan** (Touchset as AppleSet, anEvent as AppleNSEvent): (An Event of the AppleResponder class): The user has begun touching the view. You can get information about the touch by examining the Event properties. The touchset may contain more than only one touch. If you want finer event registration, use custom AppleGestureRecognizers.  
  
**TouchesCancelled** (Touchset as AppleSet, anEvent as AppleNSEvent): (An Event of the AppleResponder class): A user touch was cancelled. You can get information about the touch by examining the Event properties. The touchset may contain more than only one touch. If you want finer event registration, use custom AppleGestureRecognizers.  
  
**TouchesEnded** (Touchset as AppleSet, anEvent as AppleNSEvent): (An Event of the AppleResponder class): The user finished touching the view. You can get information about the touch by examining the Event properties. The touchset may contain more than only one touch. If you want finer event registration, use custom AppleGestureRecognizers.  
 
**TouchesMoved** (Touchset as AppleSet, anEvent as AppleNSEvent): (An Event of the AppleResponder class): One or more fingers connected to a begun touch have moved. You can get information about the touch by examining the Event properties. The touchset may contain more than only one touch. If you want finer event registration, use custom AppleGestureRecognizers.  
  
**WillMoveToSuperview** (view as AppleView): Fires before the view attaches itself to the other view.  
  
**WillMoveToWindow** (Window as Ptr): Fires before the view attaches itself to a UIWindow (resp. in that case a viewcontroller). Delivers a ptr because there is no AppleWindow class in iOSLib yet.  
  
**WillRemoveSubview** (view as AppleView): Fires before the current view will remove the subview it presents you.  