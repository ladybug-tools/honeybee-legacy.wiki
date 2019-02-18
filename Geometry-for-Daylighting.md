Daylighting Outline


# Daylighting simulations 

[Honeybee for Daylighting](Honeybee-for-Daylighting)

[Step 0 - Geometry for Daylighting](Geometry-for-Daylighting)

### Geometry for Daylighting
This section will show how to assign geometry for Daylighting. First we will import geometry from Rhino into Grasshopper, and then cover how to use that geometry to create Honeybee Surfaces. This step is important because Honeybee Surfaces make it possible to assign material information to the surfaces. This is a necessary for a daylight simulation using Radiance.

**00.00** The first step is to model geometry in Rhino. As you model, keep in mind that the geometry will be separated into groups by material. There are two ways to accomplish this:
1. Honeybee has the ability to automatically assign layer type based upon the orientation of a surface. Horizontal surfaces are treated as floors, vertical surfaces are treated as walls, and surfaces inclined more than a specified angle are roofs. Skip to step **00.00** for more detail.
2. Model the geometry on different layers, label the layers, and avoid the use of spaces in the layer names.

If you are still early in the design process and still undecided about materials, it is a good starting point to distinguish between:
- Surrounding vegetation
- Surrounding context which is hard surface 
- Floors
- Walls
- Ceilings
- Windows / Glass 

_Note: The reason for this set of distinctions is that vegetation and dark or rough surfaces absorb more light than light smooth surfaces. It is also clearly important to distinguish between opaque and transparent materials. Much more detail follows in the section on Radiance materials._ 

**00.00** Separate your geometry by material in Grasshopper. The Pipeline component can be useful for picking up geometry automatically from Rhino, which avoids the need for re-assigning geometry to the Geometry component each time you make a change. The Pipeline comonent is availalbe in Grasshopper's Params tab, as seen below:

![placeholder](https://user-images.githubusercontent.com/44324576/52950603-f6716300-337f-11e9-9b13-e01576a6ddb5.jpg)

**00.** You will need to specify the layer name, and double-click on the BREP filter in order for Pipeline to start picking geometry. 
![placeholder](https://user-images.githubusercontent.com/44324576/52950603-f6716300-337f-11e9-9b13-e01576a6ddb5.jpg)

_Note that there is a danger of Pipeline excluding some geometry based upon it's type. There can be a distinction between BREPs (boundary representations) and Extrusions (a curve extruded into a surface). Best practice is to visually confirm that Grasshopper is previewing all the geometry you intend to use. Even better, check the number of objects output from Pipeline (below, left) against the number of objects selected when you 'Select objects in Layer' through Rhino's Layers Panel (below, right)_

![placeholder](https://user-images.githubusercontent.com/44324576/52950603-f6716300-337f-11e9-9b13-e01576a6ddb5.jpg)

**00.00** Create Honeybee surfaces. Now that you have imported your geometry it is time to use this geometry to create Honeybee Surfaces and indicate which material from the Radiance Materil Library you would like to use. This is accomplished by dragging a Honeybee_Create Honeybee Surfaces component onto the canvas, and connecting your geometry to the \_geometry input terminal.

![placeholder](https://user-images.githubusercontent.com/44324576/52950603-f6716300-337f-11e9-9b13-e01576a6ddb5.jpg)

**00.00** Then connect a panel containing the name of the Radiance material you would like to assign to the surface. If you intend to create your own material, you can specify any name you like using ASCI II characters and no spaces. It is also possible to use materials from a pre-existing Radiance Material library, in which case you must copy the name from the library.
![placeholder](https://user-images.githubusercontent.com/44324576/52950603-f6716300-337f-11e9-9b13-e01576a6ddb5.jpg)

**00.00** The default Radiance Material Library contains 9 materials, which can be accessed using the Honeybee_Call from Radiance Library component.
![placeholder](https://user-images.githubusercontent.com/44324576/52950603-f6716300-337f-11e9-9b13-e01576a6ddb5.jpg)

**00.00** Observe that the output of this component contains nine materials, labeled by type. If you import a larger library, or create a longer list, you can also enter keywords to search for materials. Try 'exterior' or 'interior' as search terms to test this. 

![placeholder](https://user-images.githubusercontent.com/44324576/52950603-f6716300-337f-11e9-9b13-e01576a6ddb5.jpg)

You have now created a set of Honeybee Surfaces and indicated the name of a Radiance material from to be assigned! Proceed to the next step to learn how to define Radiance materials, and add them to the Radiance Material Lbrary.

**00.00** The most important input to define for daylighting simulations is the \_RADMaterial\_ input, which specifies the material to use in Radiance. 

_Note: Don't confuse it with the \_EPConstruction\_ input, which refers to the EnergyPlus materials and is used for Energy simulations. See either step **1.01** of [Single Zone Model - Assign Properties to Zones](https://github.com/mostaphaRoudsari/honeybee/wiki/Assign-Properties-to-Zones) or step **1.04** of [Comparing Passive Strategies - High Performance Window](https://github.com/mostaphaRoudsari/honeybee/wiki/Materials-%E2%80%90-High-Performance-Window) for more on Energy Plus Materials._

**00.00** 
Radiance Materials
    - Only use ASCI II characters (See right-hand column of the chart from wikipedia below), and never use spaces. 

    ![asciii_cropped](https://user-images.githubusercontent.com/44324576/52949946-0a1bca00-337e-11e9-8394-b9e2f23031a4.png)

- Radiance Material Library
- Opaque Materials
- Transparent / Translucent Materials
- Sky
    - 
- Radiance Inputs
     - AD - Ambient Divisions
     - AB - Ambient Bounces
     - BSDF - 
     - OCTREE
     - 
 - Types of Simulation 
    - Daylight Factor
    - Illumination Level 
    - % of time 
    - UDI Useful Daylight Illumination
    - Glare



### Defining Radiance Materials

Radiance Materials are divided into two types, opaque and transparent. Both of these types are defined by a simple text file in a very specific format. This format looks like this:

    void pastic cieling_standard

    0 
    0 
    5 0.700 0.700 0.700 0.000 0.000


Here are some notes on how to interpet this format:

    void pastic cieling_standard

'void' is simply a place-holder for a modifier. If you see 'void' it means that a modifier could be placed here, but is not currently applied. 

'void' is followed by a space, and then the type of the material. In this case the type is 'plastic' which just means opaque (it is not literally plastic). A transparent material would have 'glass' here instead of 'plastic'. 

The material type is followed by another space, and then the name of the material. In this case the name is 'cieling_standard'.

_Note: Remember when we mentioned it's important not to include spaces in the names? This is because Radiance uses a space to separate between types of data. If we had named our material 'cieling standard', with a space ( ) instead of an underscore ( \_ ), Radiance would think that the name of our material ended after 'ceiling' and it would understand there to be a fourth data entry-field: as in (1) 'void' (2) plastic (3) cieling (4) standard. This is why spaces in material names will cause errors!_

    0 
    
This zero indicates a specialized material property, zero means there is no data here.

    0
This zero _also_ indicates a second specialized material property, zero again means there is no data here.

    5 0.100 0.200 0.300 0.40 0.500_
The '5' indicates a material property, and it should be followed by five values each separated by a space. These five values are Red value (0.100), Green value (0.200), Blue value (0.300), Specularity (0.40), and Roughness (0.500).

This last line must also be followed by a line-break. In Grasshopper, you would insert this by pressing 'enter' in the panel. This is important for Radiance to parse through files with multiple materials, especially on macs.