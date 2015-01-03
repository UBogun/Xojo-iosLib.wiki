Welcome to the Xojo-iosLib wiki!

Here are just some things I would like you to keep in mind if you should consider adding your own additions:

Like written, I try to keep most methods in extension modules as deep down to the base classes as possible. Please do so too. Removing some of them when a new Xojo release adds them natively will be much easier – just one module to edit instead of several ones where such a method is laid out as a computed property.

You will see that I have put getters and setters in separate protected methods instead of adding them directly to their get and set extension methods. This may seem complicated, but please try to adapt this technique. In setting up earlier declares, I have found myself typing the same declare over and over again. It's much easier for subclasses to address the functions of their parent modules. You can see an example in iOSViewExtension/Alpha where the iOSControlExtension.Alpha declaration is used to get the view's alpha.

Please add a short documentation in your extensions and if possible add an example subview to MenuView.

