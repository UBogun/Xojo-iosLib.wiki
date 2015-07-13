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
