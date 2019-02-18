Daylighting Outline


### Geometry for Daylighting
This section will show how to assign geometry for Daylighting. First we will import geometry from Rhino into Grasshopper, and then cover how to use that geometry to create Honeybee Surfaces. This step is important because Honeybee Surfaces make it possible to assign material information to the surfaces. This is a necessary for a daylight simulation using Radiance.

**00.00** The first step is to model geometry in Rhino. As you model, keep in mind that the geometry will need to be separated into groups by material. Model the geometry on different layers, label the layers, and it can be helpful to avoid the use of spaces in the layer names.

If you are still early in the design process and still undecided about materials, create a set of layers that distinguishes between:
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

**00.00** Now that you have imported your geometry it is time to use this geometry to create Honeybee Surfaces. This is accomplished by dragging a Honeybee_Create Honeybee Surfaces component onto the canvas, and connecting your geometry to the \_geometry input terminal.
![placeholder](https://user-images.githubusercontent.com/44324576/52950603-f6716300-337f-11e9-9b13-e01576a6ddb5.jpg)

**00.00** Duplicate this step for each type of material you intend to use.

You have now created a set of Honeybee Surfaces! Proceed to the next step to learn how to create Radiance Materials, and assign them to these surfaces!


### Reading a Radiance Material Definition

Radiance Materials are divided into two types, opaque and transparent. Both of these types are defined by a simple text file in a very specific format. This format looks like this:

    #
    # cieling_standard
    #
    void pastic cieling_standard

    0 
    0 
    5 0.700 0.700 0.700 0.000 0.000



Here are some notes on how to interpet this format:


    #
    # cieling_standard
    #

These first three lines are optional, we include them here only because you may find them in some libraries of Radiance Materials. These lines are always preceeded by a pound sign (#) and they just label the name of the material for someone reading the file.

    void pastic cieling_standard

**void** - 'void' is simply a place-holder for a modifier. If you see 'void' it means that a modifier could be placed here, but is not currently applied. Modifiers might be patterns or image-based textures that affect the brightness of a material. Modifiers is an advanced topic, we don't cover it further in this tutorial.

**material type** - 'void' is followed by a space, and then the type of the material. In this case the type is 'plastic' which just means opaque (it is not literally plastic). A transparent material would have 'glass' here instead of 'plastic'. A metal material would have 'metal'.

**material name** - The material type is followed by another space, and then the name of the material. In this case the name is 'cieling_standard'.

_Note: Remember when we mentioned it's important not to include spaces in the names? This is because Radiance uses a space to separate between types of data. If we had named our material 'cieling standard', with a space ( ) instead of an underscore ( \_ ), Radiance would think that the name of our material ended after 'ceiling' and it would understand there to be a fourth data entry-field: as in (1) 'void' (2) plastic (3) cieling (4) standard. This is why spaces in material names will cause errors!_

    0 
    
**Optional Material Property** - This zero indicates a specialized material property, zero means there is no data here.

    0
**Optional Material Property** - This zero _also_ indicates a second specialized material property, zero again means there is no data here.

    5 0.100 0.200 0.300 0.40 0.500_
**Material Property Definitions** - The '5' indicates a material property, and it should be followed by five values each separated by a space. These five values are Red value (0.100), Green value (0.200), Blue value (0.300), Specularity (0.40), and Roughness (0.500).

**Line Break** - This last line must also be followed by a line-break. In Grasshopper, you would insert this by pressing 'enter' in the panel. This is important for Radiance to parse through files with multiple materials, especially on macs.

_Note that the last two values (Specularity and Roughness) are switched when compared to the values on a Honeybee_Radiance Opaque Material component! This is important to know when you start writing your own materials, otherwise you will be assigning the wrong values for roughness and specularity_

![placeholder](https://user-images.githubusercontent.com/44324576/52950603-f6716300-337f-11e9-9b13-e01576a6ddb5.jpg)


# Defining Radiance Materials - 4 Methods

There are four ways to define a Radiance material in Honeybee. Method 3 is the most straight-forward and is recommended for beginners. Accordingly, the section on Method three (below) also contains details on the meaning of material types:
1.  Provide the name of a Radiance Material that is in the Radiance Material Library
2. Write the Radiance Material defintion (as in the code from step **00.00** above) into a Grasshopper panel
3. Use one of Honeybee's components to define the material value-by-value (These components include: Honeybee_Radiance Glass Material, Honeybeee_Radiance Opaque Material, Honeybee_Radiance Metal Material, Honeybee_Radiance BSDF Material, Honeybee_Radiance Trans Material, etc.)
4. Specify the surface type and apply a default value for that type.

# Method 1 - Radiance Material Library 


**00.00** This method requires using the Radiance Material Library. The default Radiance Material Library can be accessed using the Honeybee_Call from Radiance Library component.

![placeholder](https://user-images.githubusercontent.com/44324576/52950603-f6716300-337f-11e9-9b13-e01576a6ddb5.jpg)

**00.00** Observe that the output of this component contains nine materials, labeled by type. If you import a larger library, or create a longer list, you can also enter keywords to search for materials. Try 'exterior' or 'interior' as search terms to test this. 

![placeholder](https://user-images.githubusercontent.com/44324576/52950603-f6716300-337f-11e9-9b13-e01576a6ddb5.jpg) 

**00.00** You can also create your own Radiance Material Library. This is done using the Honeybee_Add to Radiance Library component.

![placeholder](https://user-images.githubusercontent.com/44324576/52950603-f6716300-337f-11e9-9b13-e01576a6ddb5.jpg) 

**00.00** When you add to the Radiance library, you are simply writing a text file containing a list of Radiance materials. Each time you add a material, you are adding to the default library above. Use a boolean toggle and change it to True to write the file:

![placeholder](https://user-images.githubusercontent.com/44324576/52950603-f6716300-337f-11e9-9b13-e01576a6ddb5.jpg) 

**00.00** You have the option of writing at text file that is used only for this document, or for all documents you open in Honeybee. Whichever you choose, it is important that all of your materials have unique names, otherwise Honeybee and Radiance will not be able to distinguish among the materials you specify. 

![placeholder](https://user-images.githubusercontent.com/44324576/52950603-f6716300-337f-11e9-9b13-e01576a6ddb5.jpg) 

**00.00** You have the option of over-writing materials of the same name. 

![placeholder](https://user-images.githubusercontent.com/44324576/52950603-f6716300-337f-11e9-9b13-e01576a6ddb5.jpg) 

**00.00** Here is where you can specify the option for writing your radiance materials to your Honebyee library. This means that the library will be available any time you open Honeybee. You can always download another copy of this library by downloading a new copy of Honeybee. You can also edit this library by hand using a program like Notepad. By default, this file is saved here: C:\ladybug\HoneybeeRadMaterials.mat.

![placeholder](https://user-images.githubusercontent.com/44324576/52950603-f6716300-337f-11e9-9b13-e01576a6ddb5.jpg) 

# Method 2. Create a text file using a Grasshopper Panel

**00.00** This method is straight-forward. Simply type the text file you wish to create into a Grasshopper panel, and connect it to the \_RADMaterial_ input. See the example below:


![placeholder](https://user-images.githubusercontent.com/44324576/52950603-f6716300-337f-11e9-9b13-e01576a6ddb5.jpg) 

_Note If you use this method, just be certain that you press 'enter' at the end of the document to include a line-break. (this is explained above, in step **00.00**)_

# Method 3. - Define a material using a Honeybee component

Honeybee also has several components for defining Radiance materials. These will avoid problems in formatting the text correctly if you are uncomfortable with the text form materials described above. Here is an overview of Honeybee's components for creating Radiance materials:

![placeholder](https://user-images.githubusercontent.com/44324576/52950603-f6716300-337f-11e9-9b13-e01576a6ddb5.jpg)

The following descriptions are directly from the [Radiance Users Manual](http://radsite.lbl.gov/radiance/refer/usman2.pdf)

**Honeybeee_Radiance Opaque Material** is appropriate for all opaque materials which are not metallic. Plastic is a material with uncoloured highlights. It is defined by a red green and blue reflectance value, a specularity value and by a roughness value. A positive roughness value will display highlights ( uncoloured by the materials modifier ) but not show any reflections from other objects.

### **Honeybee_Radiance Metal Material**
The metal material is similar to plastic except that its highlights are modified by the material colour.

### **Honeybee_Radiance Glass Material** 
The glass type primitive is a specially modified dielectric. The material has been optimised to only produce one reflected ray and one transmitted ray through a single thin surface. In this way internal reflections are avoided. The glass type has a standard refractive index of 1.52 and all
that is needed to be defined is the transmission at normal incidence.

### **Honeybee_Radiance Trans Material** 
The trans material is basically a translucent plastic. It takes the same parameters as plastic as well as transmission factor and a transmitted specularity value. The transmission factor is the fraction of penetrating light that travels through the material. The fraction of transmitted light that is not 15 diffusely scattered is the specular transmitted value. This material is infinitely thin and will modify the colour of the scattered light.

### **Honeybee_Radiance BSDF Material** 
 for Bidirectional Scattering Distribution Function that offer the possibility of estimating the light-scattering effect of complex geometries. This would be appropriate for simulating louvers or complex shading systems. Radiance treats BSDFs like specific plastic materials that get accurate specular distributions from either procedurally defined functions or from data files. This is also considered an advanced topic and it is beyond the scope of this tutorial.

### **Mirror** 
Note that it is also possible to have a Radiance material of type 'mirror', but Honeybee does not have a component to specify such materials, so these must be specified using another method. This is considered an advanced topic, but the introductory description from Radiance's User Mannual follows:

"The mirror material is used to produce secondary source reflections. It can only be used on planar surfaces ( eg rings and polygons ) and is defined by red, green and blue reflectance values. An optional string argument may be included in the primitive to specify a different material to be used for shading non-source rays."

### **Specifying Color** 
You can see that most contain an RGB reflectance value, indicating how much of the Red, Green, and Blue components of light are absorbed versus reflected by the material. If you check in the Honeybee | 01 | Daylight Materials tab, you will see a series of components called **Honeybee_Radiance "..." By Color**. These offer the option of using an input color instead of specifying three individual RGB values. See the following example:

![placeholder](https://user-images.githubusercontent.com/44324576/52950603-f6716300-337f-11e9-9b13-e01576a6ddb5.jpg)

_Note Axel Jacobs has created a [Colour Picker for Radiance Materials](http://www.jaloxa.eu/resources/radiance/colour_picker.shtml) that may also be useful._


# Method 4. 

Resources for Opaque Materials:



List of common Radiance Materials: https://github.com/tbleicher/su2rad/blob/master/su2rad/su2radlib/ray/materials.rad

List of Radiance materials: www.lighting-materials.com

Resources for Glass Materials:

International Glazing Dabase from Lawrence Berkeley National Laboratories: https://windows.lbl.gov/software/igdb

Complex Glazing Database of translucent materials from Lawrence Berkeley National Laboratories: https://windows.lbl.gov/software/CGDB/

Resources for Metal Materials:


 and indicate which material from the Radiance Materil Library you would like to use. 

![placeholder](https://user-images.githubusercontent.com/44324576/52950603-f6716300-337f-11e9-9b13-e01576a6ddb5.jpg)


**00.00** The most important input to define for daylighting simulations is the \_RADMaterial\_ input, which specifies the material to use in Radiance. Connect a panel containing the name of the Radiance material you would like to assign to the surface. If you intend to create your own material, you can specify any name you like, as long as it uses only ASCI II characters and no spaces. It is also possible to use materials from a pre-existing Radiance Material library, in which case you must copy the name from the library.
![placeholder](https://user-images.githubusercontent.com/44324576/52950603-f6716300-337f-11e9-9b13-e01576a6ddb5.jpg)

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
