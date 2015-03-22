**Inherits from [iOSLibView](https://github.com/UBogun/Xojo-iosLib/wiki/iOSLibView)**  
**Memory leak check: untested.**  
**Status: incomplete**

This is an implementation of UIWebView, the iOS class Xojo uses for a HTMLViewer. This class brings missing features from Desktop to iOS and even adds some more. For easy access, use the HTMLViewerExtension methods. Private notifications must be enabled via a delegate; this is not done yet. For general HTML notifications please see the Notifications demo view where one notification of WebKit is captured to inform about the load progress.  
  
## Constructors
**Constructor** (anId as Ptr): Gets the Handle from a Xojo HTMLviwer or an API call. Currently there is no other constructor for this class; use the Xojo control instead.  
  
## Properties
**AllowsInlineMediaPlayback** As Boolean: If true and the HTML source owns a webkit-playinline attribute, contained videos are played inline.  
  
**CanGoBack** As Boolean (read-only): True if you cn use the _GoBack_ method.  
  
**CanGoForward** As Boolean (read-only): True if you cn use the _GoForward_ method.  
  
**DataDetectors** As [iOSLibDataDetectorType](https://github.com/UBogun/Xojo-iosLib/wiki/iOSLibDataDetectorType): Allows you to toggle the internal HTML data detectors.  
  
**GapBetweenPages** As Double: The gap in points between pages.  
  
**IsLoading** As Boolean (read-only): True if the view is currently loading.  
  
**KeyboardDisplayRequiresUserAction** As Boolean: if True, the user must tap into elements to conjure the keyboard. If False, setting the focus on them is enough.  
  
**MediaPlaybackAllowsAirPlay** As Boolean: Whether AirPlay is allowed from this view.  
  
**MediaPlaybackRequiresUserAction** As Boolean: If False, contained videos strt automatically. Default is True.  
  
**PageCount** As Uinteger (read-only): The number of pages contained in the view.  
  
**PageLength** As Double: The size of each page in points in flow direction of the view. See _PaginationMode_.  
  
**PaginationBreakingMode** As UIWebViewPaginationMode: Determines how certain CSS properties regarding column and page breaking are honored.  
  
**PaginationMode** As UIWebPaginationMode: Determines how and if the web contents are broken into pages.  
  
**ScalesPageToFit** As Boolean: If True, the website is scaled to fit the view and the user can zoom in and out.  
  
**SuppressesIncrementalRendering** As Boolean: If True, website content is not rendered while it is being loaded.  
  
## Methods
**GoBack**(): Siwthces to the URL visited before.  
  
**GoForward**(): Switches to the site visited before if the user went back.  
  
**Reload**(): Reloads the content.  
  
**RunJavaScript** (AScript As Text) As Text: Runs a JavaScript and returns its result. JavaScript must be less than 10 MB.  
  
**StopLoading**(): Stops the current load process.