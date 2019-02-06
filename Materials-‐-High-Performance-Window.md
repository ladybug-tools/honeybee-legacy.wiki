Material choices have an immense impact on energy performance. This section will illustrate how Honeybee handles materials by modeling high-performance windows.

**1.01** Here is an overview of all the modules we will add throughout the chapter on Passive Techniques. This is baseed directly upon the single-zone model we created before. The original elements appear in light grey groups below, and new elements appear in yellow.

![gh_000_overview](https://user-images.githubusercontent.com/44324576/52227404-b6a27a00-28af-11e9-8839-6854e4e642e5.png)

**1.02** Zooming in, you can see that we will create a construction for a high performance window, and connect it to the Honeybee_addHBGlz component. This will replace the default assumption about glazing with our specifications for a high-performance window.

![gh_001_passive 1](https://user-images.githubusercontent.com/44324576/52228338-6b3d9b00-28b2-11e9-8cea-4fc05f449fbb.png)

**1.03** Zooming in further, we will now walk through the process of creating a high-performance window construction. 
![gh_002_passive 1](https://user-images.githubusercontent.com/44324576/52228340-6c6ec800-28b2-11e9-9b8c-02ada07437d0.png)

**1.04** Start with the Honeybee_EnergyPlus Construction component. An Energy Plus Construction could be a single material in a single layer (i.e. solid concrete) or it could be an entire material stack (i.e. a stud-wall with gypsum on either side and insulation inside). The important thing is that you can only have one construction per zone surface. In this case we are making a window, and and we have already specified the surfaces we intend to use (see'House Windows' in step **1.02**).
_Note: it is possible to apply distinct materials to each zone surface as well. There are two methods of doing this: 1) building up the zones surface-by-surface as in the following: or 2) Creating the zones through Mass-to-Zones and then using the Honeybee_Set EP Zone Construction component to specify materials for each zone surface type. You can view these types using the Honeybee_Label Zone Surfaces component._

- Image of zone built up by surfaces
- Rhino image
- Grasshopper of Option 2
- Image of mass-to-zones zone labeled in Rhino

**1.05** When specifying windows in Honeybee you have two options, on one hand you can build up the stack of the window you wish to use, which might look like:pane of glass, air gap, pane of glass, air gap, pane of glass for triple glazed windows. 

**1.06** Alternatively, you can use the EnergyPlus Window Material component if you have figures from the manufacturer that describe the entire window assembly rather than the individual elements. 

**1.??** As you can see below, when we compare the Energy Balance Diagram of the house with and without the high performance window, it significantly reduces solar heat gain.
![001_nostrategyvshighperformancewindow](https://user-images.githubusercontent.com/44324576/52350919-e2496f80-2a29-11e9-9614-7e161f37bb3c.gif)