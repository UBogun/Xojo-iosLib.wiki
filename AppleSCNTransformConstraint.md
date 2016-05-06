**Inherits from [AppleSCNConstraint](https://github.com/UBogun/Xojo-iosLib/wiki/AppleSCNConstraint)**  
**Memory leak check: not yet done.**  
**Status: complete.**
  
_An SCNTransformConstraint object runs a block that you specify to compute a new transformation (position, rotation, and scale) for each node affected by the constraint._   
    
> See the superclass for additional features of constraints
  
##Constructor
**Constructor** (EvaluteInWorldSpace As Boolean, Block As AppleBlock): Creates a new transform constraint. If EvaluteInWorldSpace is False, evaluates the constraint relative to the local coordinate space of each constrained node. If true, evaluates in the scene's world coordinates.  
  
> See the private TransformBlockTemplate method for the block structure.