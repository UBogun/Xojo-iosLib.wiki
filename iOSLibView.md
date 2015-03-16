**Inherits from [iOSLibResponder](https://github.com/UBogun/Xojo-iosLib/wiki/iOSLibResponder)**  
**Memory leak check: slight leak. For 10 mio creations, about 20 MB of RAm stay uncleared.**  
**Status: incomplete**

This is an implementation of UIView, a base class for most of the visible objects on an iOS screen. UIVIew is in itself a layer ou can use for displaying content but also a frame for stacked image layers. _I would highly recommend to read Apple's docs on UIView because it can give you access to not only a lot of GPU-based animation features but also can be a very efficient performance booster. If you install a layer with a frame image for example, there is no need to redraw it in a Canvas each time the paint event is called. Instead, UIView just copies the content and mixes it with other layers for the final representation._

## Constructor
**Constructor** (aFrame AS NSRect): Creates a View with the passed dimensions.