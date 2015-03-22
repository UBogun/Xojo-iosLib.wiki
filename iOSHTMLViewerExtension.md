This extension brings back some missing features the desktop HTML viewers offer and even adds a few more. For full access, address the _iOSLibWebView_ property.  
  
## Properties
**AllowInlineMediaPlayback** As Boolean: If true, can play embedded videos.  
  
**AllowAirPlay** As Boolean: If True, can stream to AirPlay.

**CanGoBack** As Boolean (read-only): True if the user can return to a previously visited site.  
  
**CanGoForward** As Boolean (read-only): True if you can use the _GoForward_ method.  
  
**iOSLibWebView** As iOSLibWebView: Lets you address the [iOSLibWebView / UIWebView](https://github.com/UBogun/Xojo-iosLib/wiki/iOSLibWebView) instance of the HTLViewer for full access to its features.
  
**IsLoading** As Boolean (read-only): True if the Viewer is currently loading data.  
  
**PlayMediaAutomatically** As Boolean: If True, starts videos without user interaction.  
  
**ScalesPageToFit** As Boolean: If True, displayed content is scaled and user zoom is enabled.  
  
**SuppressRenderWhileLoad** As Boolean: If true, will not render content while it is being loaded.  
  
## Methods
**GoBack**(): Goes to the site visited previously.  
  
**GoForward**(): If _GoBack_ was used before, lets you return to the previously watched content.  
  
**Reload**(): Reloads the current content.  
  
**RunJavaScript** (AScript As Text) A Text: Runs a Javascript ≤ 10 MB and returns its result.   
  
**StopLoading**(): Does exactly that.  
  

