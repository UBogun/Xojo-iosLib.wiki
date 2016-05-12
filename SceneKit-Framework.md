SceneKit is Apple’s 3D engine. It makes programming 3D and physics simulations as well as games quite easy. If you have programmed with SpriteKit before, you will find many similarities. Basically, everything depends on the SCNView, a UIView subclass for displaying SceneKit scenes, in iOSLib AppleSCNView. 
Like with SpriteKit, you will usually not use this class directly but the custom control iOSLibSCNView instead. It receives the view events directly forwarded by the view and offers convenience methods to manipulate the view. As usual, you can address the view directly via the ID property of iOSLibSCNView, but its internal events will not fire but instead be forwarded to the control.  
  
## Classes
* [**AppleSCNView**](https://github.com/UBogun/Xojo-iosLib/wiki/AppleSCNView): The core class of SceneKit, the view for rendering and displaying SceneKit content.   
* [**AppleSCNNode**](https://github.com/UBogun/Xojo-iosLib/wiki/AppleSCNNode): While the view is the control counterpart, a SCNNode is the core class that builds the node structure everything in SceneKit is attached to.
* [AppleSCNAction](https://github.com/UBogun/Xojo-iosLib/wiki/AppleSCNAction): A class to add actions and animations to nodes.
* [AppleSCNAnimationEvent](https://github.com/UBogun/Xojo-iosLib/wiki/AppleSCNAnimationEvent): Gives you a possibility to attach a custom method to an animation.
* [AppleSCNAudioPlayer](https://github.com/UBogun/Xojo-iosLib/wiki/AppleSCNAudioPlayer): An audio player specialized for SceneKit directional sounds that works with AVAudio or its own source.
* [AppleSCNAudioSource](https://github.com/UBogun/Xojo-iosLib/wiki/AppleSCNAudioSource): A container for sound effect or music files.   
* [AppleSCNCamera](https://github.com/UBogun/Xojo-iosLib/wiki/AppleSCNCamera): A camera object that can be attached to nodes.
* [AppleSCNConstraint](https://github.com/UBogun/Xojo-iosLib/wiki/AppleSCNConstraint): Like a layoutconstraint, a SCNconstraint makes auto-positioning (and rotating) of nodes possible. Abstract superclass, only usable by one of its subclasses:
 * [AppleSCNBillboardConstraint](https://github.com/UBogun/Xojo-iosLib/wiki/AppleSCNBillboardConstraint): Automatically adjusts a node’s orientation so that it always points toward the pointOfView node currently being used to render the scene. 
 * [AppleSCNLookAtConstraint](https://github.com/UBogun/Xojo-iosLib/wiki/AppleSCNLookAtConstraint): A constraint to align a node’s orientation always to another node.
 * [AppleSCNIKConstraint](https://github.com/UBogun/Xojo-iosLib/wiki/AppleSCNIKConstraint): A constraint for applying inverse kinematics to nodes connected as joints.
 * [AppleSCNTransformConstraint](https://github.com/UBogun/Xojo-iosLib/wiki/AppleSCNTransformConstraint): A constraint class for custom constraints.
* [AppleSCNGeometry](https://github.com/UBogun/Xojo-iosLib/wiki/AppleSCNGeometry):The base class for a 3-dimensional shape.
 * [AppleSCNBox](https://github.com/UBogun/Xojo-iosLib/wiki/AppleSCNBox): A Geometry subclass for six-sided polyhedrons whose faces are all rectangles. The edges and corners of a box may be square or rounded.
 * [AppleSCNCapsule](https://github.com/UBogun/Xojo-iosLib/wiki/AppleSCNCapsule): A geometry subclass that models a right circular cylinder whose ends are capped with hemispheres.
 * [AppleSCNCone](https://github.com/UBogun/Xojo-iosLib/wiki/AppleSCNCone): A geometry subclass that models a right circular cone or frustum.
 * [AppleSCNCylinder](https://github.com/UBogun/Xojo-iosLib/wiki/AppleSCNCylinder): A geometry subclass that models a right circular cylinder.
 * [AppleSCNFloor](https://github.com/UBogun/Xojo-iosLib/wiki/AppleSCNFloor): A geometry sublass for creating an endless floor geometry.
 * [AppleSCNPlane](https://github.com/UBogun/Xojo-iosLib/wiki/AppleSCNPlane): A geometry sublass that models a rectangular, one-sided plane of specified width and height, like a wall.
 * [AppleSCNPyramid](https://github.com/UBogun/Xojo-iosLib/wiki/AppleSCNPyramid): A geometry subclass for modeling right rectangular pyramids.
 * [AppleSCNShape](https://github.com/UBogun/Xojo-iosLib/wiki/AppleSCNShape): A geometry subclass that models a geometry from a BezierPath, optionally extruding it.
 * [AppleSCNSphere](https://github.com/UBogun/Xojo-iosLib/wiki/AppleSCNSphere): A geometry subclass that models a sphere / ball.
 * [AppleSCNText](https://github.com/UBogun/Xojo-iosLib/wiki/AppleSCNText): A geometry subclass that creates an object from text and optionally extrudes it.
 * [AppleSCNTorus](https://github.com/UBogun/Xojo-iosLib/wiki/AppleSCNTorus): A geometry subclass that models a ring or donut shaped object.
 * [AppleSCNTube](https://github.com/UBogun/Xojo-iosLib/wiki/AppleSCNTube): A geometry subclass that models a tube or pipe.
* [AppleSCNGeometryElement](https://github.com/UBogun/Xojo-iosLib/wiki/AppleSCNGeometryElement): A class for defining how vertices are connected to form a geometry.
* [AppleSCNHitTestResult](https://github.com/UBogun/Xojo-iosLib/wiki/AppleSCNHitTestResult): The result returned from a HitTest method.
* [AppleSCNLevelOfDetail](https://github.com/UBogun/Xojo-iosLib/wiki/AppleSCNLevelOfDetail): A LevelOfDetail object allows you to use lower resoluted geometries for different camera distances.
* [AppleSCNLight](https://github.com/UBogun/Xojo-iosLib/wiki/AppleSCNLight): A class responsible for lighting scenes.
* [AppleSCNMaterial](https://github.com/UBogun/Xojo-iosLib/wiki/AppleSCNMaterial): A class for managing lighting and shading properties associated with a geometry.
* [AppleSCNMaterialProperty](https://github.com/UBogun/Xojo-iosLib/wiki/AppleSCNMaterialProperty): A class for managing the visual properties of a AppleSCNMaterial.
* [AppleSCNMorpher](https://github.com/UBogun/Xojo-iosLib/wiki/AppleSCNMorpher): A class for transitioning nodes between different geometries.  
* [AppleSCNParticleSystem](https://github.com/UBogun/Xojo-iosLib/wiki/AppleSCNParticleSystem): A class for automatically rendering and simulating multitude of particles, small system sprites.
* [AppleSCNParticlePropertyController](https://github.com/UBogun/Xojo-iosLib/wiki/AppleSCNParticlePropertyController): A class for modifying Particles created by a ParticleSystem with CAAnimations.
* [AppleSCNPhysicsBehavior](https://github.com/UBogun/Xojo-iosLib/wiki/AppleSCNPhysicsBehavior): A class for defining the results of phyiscs simulations, like joints working together or a rolling wheel. This class is only a frame for its subclasses and has no properties nor methods.
* [AppleSCNPhysicsBody](https://github.com/UBogun/Xojo-iosLib/wiki/AppleSCNPhysicsBody): A class necessary to add physical force calculations and collision detections to nodes.  
* [AppleSCNPhysicsContact](https://github.com/UBogun/Xojo-iosLib/wiki/AppleSCNPhysicsContact): An event object SceneKit creates to describe collisions between node’s PhysicsBodies.
* [AppleSCNPhysicsShape](https://github.com/UBogun/Xojo-iosLib/wiki/AppleSCNPhysicsShape): The class to define collision boundaries for nodes.
* [AppleSCNPhysicsWorld](https://github.com/UBogun/Xojo-iosLib/wiki/AppleSCNPhysicsWorld): The objects that simulates physical forces and checks for collisions in a scene.  
* [AppleSCNScene](https://github.com/UBogun/Xojo-iosLib/wiki/AppleSCNScene): An object that represents a 3-dimensional scene for rendering, also methods for loading scene files.
  
## Helper Classes
* [AppleSCNAnimatableObject](https://github.com/UBogun/Xojo-iosLib/wiki/AppleSCNAnimatableObject): Is a subclass of AppleObject used as an Interface kind superclass to integrate SCNAnimatable protocol methods and properties into several classes.
* [AppleSCNHitTestingDictionary](https://github.com/UBogun/Xojo-iosLib/wiki/AppleSCNHitTestingDictionary): A dictionary subclass for hittests.  
* [AppleSCNPhysicsWorldContactTestOptionsDictionary](https://github.com/UBogun/Xojo-iosLib/wiki/AppleSCNPhysicsWorldContactTestOptionsDictionary): A dictionary subclass for contact tests on the AppleCSNPhysicsWorld object.
* [AppleSCNPhysicsShapeOptionDictionary](https://github.com/UBogun/Xojo-iosLib/wiki/AppleSCNPhysicsShapeOptionDictionary):  A dictionary subclass for AppleSCNPhysicsShape constructors.
* [AppleSCNViewInitializationDictionary](https://github.com/UBogun/Xojo-iosLib/wiki/AppleSCNViewInitializationDictionary): A dictionary for the constructor of AppleSCNView objects.