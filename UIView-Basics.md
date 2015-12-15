In iOS, every control you see on the device is a subclass based on UIView (AppleView in iOSLib terms). A UIView is simply a rectangular piece of screen space. The Xojo analogy is a control, or rather iOSControl for iOS. That’s why you can access AppleView features on everything visible – the controlextension adds the UIView features transparently to everything based on iOSControl.  
  
If you take a closer look into the [AppleView](https://github.com/UBogun/Xojo-iosLib/wiki/AppleView) class, you will notice that it is much more than just a rectangular array of pixels. It is indeed a container that takes care about the visualization of its defined area, and its final look can be the result of computations based on its contents. The number of features can be quite overwhelming. That's why I try to break it up a bit into smaller pieces.  
  
## Construction time
The constructor takes a NSRectangle as input parameter. Makes sense, because a rectangular shape needs to have rectangular dimensions. So your create a new UIView like `Dim myNewView As New AppleView (FoundationFramework.NSMakeRect (0,0,100,100)`would create a square at the upper left of the screen (if you add it to the screen view, that is). To be honest, you will rarely do so but use one of the specialized UIView subclasses. Anyway, they may have additional parameters in their constructors, but you will always have to define their rectangle.  
In the majority of cases, you will place the control on the Xojo IDE workspace visually.  
  
## Basic properties
**Frame**
The rectangle you pass creates the frame property of the view. You can change this property (or its derived properties x, y, width and height) later to move the view freely around the device screen (but should be aware that layoutconstraints you attached to the view may interfere with your wish). Additionally, construction of a view defines its  
  
**Bounds** property as well. The bounds are simply the coordinates of the view in its own coordinate system. So for a UIView with a _Frame_ property of (50,50,100,100), its _Bounds_ would be (0,0,100,100).  
What is that good for? If you want to manipulate the position or size of a view, use its _Frame_ property. If you are addressing it from inside, like to position another subview, use the _Bounds_ property.  
  
You’ll find some good illustrations at the beginning of this [lecture footage.](http://de.slideshare.net/onoaonoa/cs193p-lecture-5-view-animation) 
  

