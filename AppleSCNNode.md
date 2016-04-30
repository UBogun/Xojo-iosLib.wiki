**Inherits from [AppleSCNObject](https://github.com/UBogun/Xojo-iosLib/wiki/AppleSCNObject)**  
**Memory leak check: not yet done.**  
**Status: incomplete.**
  
_An SCNNode object represents a portion of a scene graph. A node by itself has no visible content when the scene containing it is rendered—it represents only a position in space (and transformation of coordinate spaces) relative to its parent node. To construct a scene, you use a hierarchy of nodes to create its structure, then add lights, cameras, and geometry to nodes to create visible content._  
  
## Constructors
**Constructor**(): Creates a node object.  
  
**Constructor** (Geometry As AppleSCNGeometry): Creates a node object with the specified geometry attached.  
  
## Properties 
**Camera** As AppleSCNCamera: The camera attached to the node.  
To use a camera for displaying a scene, set the the pointOfView property of the view (or layer or renderer) displaying the scene to the node containing the camera. A camera looks in the direction of the node’s negative z-axis, so you aim the camera by changing the position and orientation of the node containing it. You control geometric and optical parameters of the camera—projection, field of view, and depth of field—using the attached SCNCamera object.  
  
**Constraints** As AppleArray of AppleSCNConstraint: A list of constraints affecting the node’s transformation.  
  
**Geometry** As AppleSCNGeometry: The geometry attached to the node.  
A node can have only one geometry attached to it. To combine geometries so they can be controlled or animated together, create a node with no geometry and add other nodes to it.  
  
**Light** As AppleSCNLight: The light attached to the node.    
  
**Name** As Text: A name associated with the node.  
  
