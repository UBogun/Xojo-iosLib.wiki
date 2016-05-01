**Inherits from [AppleObject](https://github.com/UBogun/Xojo-iosLib/wiki/AppleObject)**  
**Memory leak check: not yet done.**  
**Status: incomplete, materialWithMDLMaterial Constructor missing.**
  
_An SCNMaterial object manages the lighting and shading attributes associated with the surface of a geometry that define its appearance when rendered. When you create a material, you define a collection of visual attributes and their options, which you can then reuse for multiple geometries in a scene._  
  
_A material has eight visual properties, listed in Configuring a Material’s Visual Properties, each of which defines a different part of SceneKit’s lighting and shading process. Each visual property is an instance of the SCNMaterialProperty class that provides a solid color, texture, or other 2D content for that aspect of SceneKit’s rendering. The material’s lightingModelName property then determines the formula SceneKit uses to combine the visual properties with the lights in the scene to produce the final color for each pixel in the rendered scene. For more details on the rendering process, see Lighting Models._  
  
_You attach one or more materials to an instance of the SCNGeometry class using its firstMaterial or materials property. Multiple geometries can reference the same material. In this case, changing the attributes of the material changes the appearance of every geometry that uses it._  
  
## Constructors
**Constructor** (): Creates a new material object.  
  
## Properties
**Ambient** As AppleSCNMaterialProperty: An object that manages the material’s response to ambient lighting. (read-only)  
  
**AmbientOcclusion** As AppleSCNMaterialProperty: An object that provides color values to be multiplied with the ambient light affecting the material. (read-only) _Available in iOS 9.0 and later._    
  
**BlendMode** As SCNBlendMode: The mode that determines how pixel colors rendered using this material blend with other pixel colors in the rendering target. Default Alpha.   
  
SCNBlendMode | Definition
----- | ------
Alpha | Blend by multiplying source and destination color values by their corresponding alpha values.
Add | Blend by adding the source color to the destination color.
Subtract | Blend by subtracting the source color from the destination color.
Multiply | Blend by multiplying the source color with the background color.
Screen | Blend by multiplying the inverse of the source color with the inverse of the destination color.
Replace | Blend by replacing the destination color with the source color, ignoring alpha.  
  
**Diffuse** As AppleSCNMaterialProperty: An object that manages the material’s diffuse response to lighting. (read-only)    

  