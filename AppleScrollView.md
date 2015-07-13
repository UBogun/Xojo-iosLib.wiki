**Inherits from [AppleView](https://github.com/UBogun/Xojo-iosLib/wiki/AppleView)**  
**Memory leak check: not yet done.**  
**Status: incomplete.**

This is an implementation of UIScrollView, a subclass of UIView that can contain a ContentView that is bigger than its own bounds which it can scroll and zoom.  

## Constructor
**Constructor** (aFrame AS NSRect): Creates a new UIScrollView with the dimensions in aFrame. Adds two custom GestureRecognizers to itself to enabled double-tap in- and two-finger-tap out-zooming.  
  
## Properties
**AlwaysBounceHorizontal** As Boolean: Whether bouncing always occurs when horizontal scrolling reaches the end of the content view. Default False.  
  
**AlwaysBounceVertical** As Boolean: Whether bouncing always occurs when vertical scrolling reaches the end of the content view. Default False.  
  
**Bounces** As Boolean: Whether the scroll view bounces past the edge of content and back again.  
  
**BouncesZoom** As Boolean: Whether the scroll view bounces past the maximum dimensions during a Zoom operation or simply stops at the limit.  
  
**ContentInset** As UIEdgeInsets: The distance that the content view is inset from the enclosing scroll view.  
  
**ContentOffset** As NSPoint: The point at which the origin of the content view is offset from the origin of the scroll view.  
  


## Methods
**AnimateContentOffset** (Offset As NSPoint): Animates the contentOffset change.  
  
**CenterContentView**(): a convenience method for centering the contentView after a rescale of the content so that a minification will not push the content to the upper left corner. Called automatically by the _DidZoom_ event. Override informOnDidZoom or didZoom if you don't want this to happen.  
  
**FlashScrollIndicators**(): Makes the scrollbars show shortly.  
  
**SetContentInset** (Top, Left, bottom, right as double): Sets the distance of the content to the outer borders. _AppleScrollViewer convenience method for contentInset._ 
  
**SetContentOffset** (Left As Double, Top as Double, _opt._ animated as boolean = true: Sets the offset of the contentview's content to the bounds’ origin of the contentview. _AppleScrollViewer convenience method for contentOffset/AnimateContentOffset._  
  
**ScrollToRect** (Rect As NSRect / X, Y, W, H As Double (AppleScrollViewer): Animates the visible content to the defined rect if within the zoom parameters.  
  
**SetZoomScale** (Value As Double): Animates _ZoomScale_ to the new value.  
  
**ZoomToRect (ARect As NSRect / x, y, width, height as double; _opt._ Animated as Boolean = true): Zooms to the new rect if inside zoom parameters.  
   
