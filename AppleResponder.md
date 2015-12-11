**Inherits from [AppleObject](https://github.com/UBogun/Xojo-iosLib/wiki/AppleObject)**  
**Memory leak chec: n/a.**  
**Status: Fairly complete. inputviewcontroller class, UndoManager missing, UserActivity classes must be filled with functions.**  

This is an implementation of UIResponder, a subclass of NSObject that carries a lot of features available for most of the visible controls, especially Touch- and motion handling. You do not use NSResponder by itself but one of its many subclasses.

## Constructor
**no constructor**: See above.  
  
## Properties 
**CanBecomeFirstResponder** As Boolean (read-only): True if the control can receive the focus. 
  
**CanResignFirstResponder** As Boolean (read-only): True if the control can lose the focus. 
  
**InputAcessoryView** As AppleView (read-only): The custom input accessory view to display when the receiver becomes the first responder.  
  
**InputAssistantItem** As AppleTextInputAssistantitem (read-only): The input assistant to use when configuring the keyboard’s shortcuts bar. 
  
**InputView** As AppleView (read-only): The custom input view to display when the receiver becomes the first responder.  
  
**IsFirstResponder** As Boolean (read-only): True if the control has the focus.
  
**KeyCommands** As AppleArray (read-only): The key commands that trigger actions on this responder.  
  
**NextResponder** As AppleResponder (read-only): The next responder in the responder chain.  
  
**TextInputContextIdentifier** As Text (read-only): An identifier signifying that the responder should preserve its text input mode information.
  
**TextinputMode** As AppleTextInputMode (red-only): The text input mode for this responder object.  
  
**UserActivity** As AppleUserActivity: An object encapsulating a user activity supported by this responder.