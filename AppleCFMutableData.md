**Inherits from CFObject**  
**Memory leak check: not yet done**  
**Status: Almost undone**  
  
CFMutableData is the mutable form of CFData and can be toll-free bridged with NSMutableData objects.  
  
##Constructors
**Constructor** (Capacity as Integer): Creates a new CFMutableData object with capacity for _Capacity_ bytes.  
  
    
##Methods
**Copy**(CFData As AppleCFData, _opt._ Capacity As Integer = 0) As AppleCFMutableData: Returns an immutable copy of a CFData. You can use this method to convert an immutable CFData to its mutable form.  
_Capacity_ must be equal to or bigger than _CFData_ or 0, meaning the capacity is unlimited.  
  

