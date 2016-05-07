**Inherits from [AppleObject](https://github.com/UBogun/Xojo-iosLib/wiki/AppleObject)**  
**Memory leak check: not yet done.**  
**Status: completed, but could maybe use convenience methods for the property constants.**
  
_An SCNParticleSystem object automatically creates, animates, and renders a system of particles—small image sprites—according to a high-level simulation whose general behavior you specify. Use particle systems to create effects such as smoke, rain, confetti, and fireworks._   
  
  
## Constructors
**Constructor** (): Creates a new particle system.  
  
**Constructor** (ParticlesystemName as Text, inDirectoy as Text): Loads a particle system from a file in the app’s bundle resources.  

  
## Properties
**Acceleration** As SCNVector3: The constant acceleration vector, in units per second per second, applied to all particles in the system. Animatable. Default {0.0, 0.0, 0.0}  
  
**AffectedByGravity** As Boolean: Whether gravity, as defined by the scene’s physics simulation, affects the motion of particles. Default False.    
  
**AffectedByPhsicsField** As Boolean: Whether physics fields in the scene affect the motion of particles. Default False.  
  
**BirthDirection** As SCNParticleBirthDirection: The possible initial directions for newly spawned particles, relative to the emitter shape. Default is ConstantDirection.  
   
SCNParticleBirthDirection | Definition
------- | ----
Constant | The emitting direction is the same for all particles. When using this mode, the emittingDirection property determines the base direction for all particles, and the spreadingAngle property adds random variation to this direction.
SurfaceNormal | The emitting direction for each particle is along the surface normal vector at the point where the particle is emitted. The particle system creates new particles at points in space defined by the emitterShape geometry. When a new particle is emitted, the geometry’s surface normal vector at the point nearest the particle determines the particle’s initial direction. (Note that the birthLocation property defines where particles may be created relative to the emitterShape geometry.) This value has no effect if the emitterShape property value is nil.
RandomDirection | SceneKit randomizes the emitting direction for each particle.  
  
**BirthLocation** As SCNParticleBirthLocation: The possible locations for newly spawned particles, relative to the emitter shape. Default is surface.  
   
SCNParticleBirthLocation | Definition
---- | ----
Surface | New particles can be created at any location on the surface of the emitter shape.
Volume | New particles can be created at any location within the volume of the emitter shape. This value applies only when the emitterShape property specifies one of SceneKit’s built-in basic geometries (SCNPlane, SCNBox, SCNSphere, SCNPyramid, SCNCone, SCNCylinder, SCNCapsule, SCNTube, and SCNTorus).
Vertex | New particles can be created at only at the locations of the vertices in the emitter shape.
  
**BirthRate** As Double: The number of particles spawned during each emission period. Animatable. Default 1.0.  
  
**BirthRateVariation** As Double: The range of randomized particle birth rate values. Animatable. Default 0.0.  
  
**BlackPassEnabled** As Boolean: Whether SceneKit renders particles in black before rendering the particle image. Default False.  
  
**BlendMode** As SCNParticleBlendMode: The blending mode for compositing particle images into the rendered scene.  
  
SCNParticleBlendMode | Definition
---- | ----
Additive | The source and destination colors are added together.
Subtract | The source color is subtracted from the destination color.
Multiply | The source color is multiplied by the destination color.
Screen | The source color is added to the destination color times the inverted source color.
Alpha | The source and destination colors are blended by multiplying the source alpha value.
Replace | The source color replaces the destination color.
