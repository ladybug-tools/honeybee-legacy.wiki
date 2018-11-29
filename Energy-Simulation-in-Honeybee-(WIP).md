# Energy Simulation in Honeybee

This is a walk-through of creating an energy model using Honeybee. It covers creating suitable geometry in Rhino, specifying all the input properties and settings necessary for running an energy model, sending the energy model to a simulation engine, and interpreting the results of that simulation. 

## Overview of Honeybee Energy Modeling Workflow
![000_honeybee relation to other engines](https://user-images.githubusercontent.com/44324576/49177299-298df280-f34d-11e8-9f48-40bc1bac363c.jpg)

It's important to make one distinction clear: Honeybee does not actually run simulations.  Honeybee is an interface that creates instructions for other software programs to run simulations. As of Nov, 2018 Honeybee has interfaces to four analysis engines: 1. Radiance for point-in-time lighting, 2. Daysim for lighting over time, 3. Energy+ for energy and resource consumption, and 4. Open Studio for integration of Radiance and Energy+. For more information see Our Story on Ladybug.tools website.

This tutorial will deal primarily with the third engine--Energy +. This engine creates an energy model that tracks the movement of heat in and out of 3D zones. Each zone represents a thermally distinct space. So, a building can be treated as a single zone, or it can be studied in more detail by treating each room as a separate zone. Honeybee has tools for creating these zones from geometry modeled in Rhino. Each zone is modeled as a closed 3D shape, and Honeybee has tools for assigning thickness and material properties to each surface of a zone. Windows and doors are treated as sub-elements which 'belong' to a particular surface of a zone.

These zones are the unit of analysis. To track the heat moving in and out of each zone over a period of time (i.e. an entire year), the simulation will run in time-steps (i.e. 10-minute intervals). As we set up the simulation, we will assign characteristics to each of these time steps. For example, we can refer to climate data for simulating conditions outside the zone, like outdoor hourly air temperature. We can also simulate conditions inside the zone using inputs like occupancy schedules or equipment schedules. It is also possible to specify how equipment will respond to these conditions by specifying thermostat set points.

Once we have used Honeybee to enter all the information we want to consider, we will instruct Honeybee to 'run' the simulation. At this point, Honeybee sends the inputs described above as a set of instructions to the Energy+ simulation engine. The simulation engine will then run through each time-step of the specified period, and and return the output calculations to Honeybee. Honeybee has tools to analyze these results. For example it can retreive specific metrics, visualize the energy balance of each zone, compare zones to each other, and aggregate results from several zones.

As we analyze these results, we will check them for reasonablenes, and identify which factors are contributing most to the energy use of the building. At this point, we have established a feedback cycle through which we can begin to alter to the design and test the impact on performance.

Common reasons for energy modeling include:
1. Informing design 
2. Forecasting energy use
3. Creating convincing arguments for design ideas
4. Building design intuition
5. Sensitivity analysis
6. Calculating payback periods for energy conservation measures (ECMs)
7. Code compliance
8. LEED BREAM or DGNB compliance

This guide is sufficient for the first five goals, but the nuances necessary to calculate payback periods and create code-compliant models are beyond the scope of this tutorial. 

## What results can I expect? 
Energy modeling uses the first law of Thermodynamics, which states that Energy can never be created or destroyed, to track energy moving in and out of a building. Heat entering the building might include heat from people, heat from computers/appliances, heat from light bulbs, solar heat through windows, and heat from heating systems like radiators. Heat losses might be the result of conduction through the envelope, cool air seeping through walls, and through deliberate ventilation. These are tallied in a balance sheet:

![001_energy_balance](https://user-images.githubusercontent.com/44324576/49155416-2c6fef80-f31b-11e8-88c3-f52a9aa72e7b.JPG)

## What assumptions is this based on?
, the conduction through the walls, solar gains through the windows, occupancy schedules of people, energy consumption from lighting, operation schedules of internal equipment, and the resource consumption of heating, ventilation and air-conditioning (HVAC) equipment. The simulation accounts for your specific geometry and the movement of the sun, but it does not provide levels of lighting inside the space. For daylighting simulations, refer to our guide to Honeybee for Daylighting. 

Section about thermal comfort and flawed measures. 

The specific metrics returned are as follows:

QUESTION: Are these assumptions accurate? What are all the metrics we can get out of these simulations? Ask Mostapha for help creating a list of all metrics.


## Quick-Start guide to Energy Modeling in Honeybee
0. Installing Honeybee and Ladybug
1. Create geometry for zones in Rhino
2. Assign default properties to each zone
3. Change these properties to reflect your design intent
4. Assign a local climate 
5. Run the model
6. Load the results
7. Understand the results
8. Try a different strategy
9. Re-run the test to improve your design

## 0.00 Installing Ladybug and Honeybee
Ladybug and Honeybee work in tandem, so it is necessary to install both to work in Honeybee. You can find instructions for installing the software here: [Installation instructions](https://github.com/mostaphaRoudsari/ladybug/wiki/Installation-Instructions).

## 1.00 Creating Zone Geometry:
The Energy+ simulation engine has established conventions for understanding zone geometry. This section covers defining that geometry.

1.01 Here is the example project we will analyze:
![00_axo](https://user-images.githubusercontent.com/44324576/48569753-de162600-e902-11e8-9be4-cc85de7eee54.jpg)

1.02 In a simplified energy model, the entire house can be treated as a single zone:
![005_single zone_overlay](https://user-images.githubusercontent.com/44324576/48569892-38af8200-e903-11e8-8f9e-eed633a5f163.jpg)

1.03 A more nuanced energy model would treat each room as a separate zone:
![006_multi zone_overlay](https://user-images.githubusercontent.com/44324576/48569893-39e0af00-e903-11e8-8f5c-1916fd4197d7.jpg)

1.04 Neighboring zones must be co-planar.
![006_multi zone_coplanar](https://user-images.githubusercontent.com/44324576/48576313-7bc62100-e914-11e8-9b86-43e400a65c90.jpg)

1.05 Each zone must be a closed 3D shape.
![010_closed shape thickness](https://user-images.githubusercontent.com/44324576/48571288-c5a80a80-e906-11e8-9341-3ceb166c3f79.jpg)

1.06 Each surface of the zone is modeled as a flat plane, which will later be labeled with names and assigned properties.
![011_labels](https://user-images.githubusercontent.com/44324576/48571833-27b53f80-e908-11e8-82b0-4592fae18767.jpg)

1.07 Windows and doors are represented as surfaces. They will be assigned as "belonging" to one of the zone surfaces, and should be co-planar with the associated zone surface. Windows and doors should not share corners or edges with the zone geometry.
![012_boundary](https://user-images.githubusercontent.com/44324576/48570921-c68c6c80-e905-11e8-8a0b-786f44afddfb.jpg)




## 1.10 Additional Notes on Zone Geometry:

https://discourse.ladybug.tools/t/energy-modeling-of-a-cylindrical-tall-building-with-diagrid-structural-thermal-mass/1218
Notes on curved geometry here

1.11 Neighboring zones must also have identical surface areas. This creates a problem for three areas of our example. In the image below, examine 1) the wall of zone 5 shared with zone 1 and zone 2, 2) the wall of zone 3 shared with zone 5 and zone 4, 3) the wall of zone 5 shared with zone 6 and zone 7.
![09_parallelintro](https://user-images.githubusercontent.com/44324576/48578327-a23a8b00-e919-11e8-987e-8231ff0f23f9.jpg)

1.12 It is important that surfaces touching more than one zone are split at each zone junction. Otherwise, there is a mis-match in the surface area calculation for heat leaving zone 1 and zone 2 versus heat arriving in zone 5. 
![08_parallel](https://user-images.githubusercontent.com/44324576/48577773-4a4f5480-e918-11e8-9614-fd894bf00c0f.jpg)

1.13 This can be solved by drawing a 2D polyline around the base of zone 5 which has an extra anchor point at the junction between zones 1 and 2, and then extruding that polyline as a solid.
![09_extra control point_edit](https://user-images.githubusercontent.com/44324576/49099463-cda26b80-f271-11e8-85de-ce351ff72259.jpg)

1.14 When creating geometry by extruding closed curves in Rhino, be absolutely certain that there are not any self-overlapping edges. This will result in errors, like zones with an impossibly large surface areas for their volume. Heat-transfer calculations rely on surface area, so this will create errors in the analysis. 
![014_cleanliness](https://user-images.githubusercontent.com/44324576/48574730-3b64a400-e910-11e8-8a96-03959e2668c3.jpg)

1.15 Zones can be represented by curved geometry as well.
QUESTION: Are there known problems with curved zones?

1.16 In very advanced examples double-height spaces and atriums can be treated as a single zone or as separate zones stacked on top of each other depending upon the questions you wish to answer.
![013_atrium](https://user-images.githubusercontent.com/44324576/48573942-26871100-e90e-11e8-8b5e-b6bc956db10c.jpg)

1.17 These spaces should be treated as follows:
![013_doubleheight_cut](https://user-images.githubusercontent.com/44324576/48573943-27b83e00-e90e-11e8-919c-aa03bb6f75f0.jpg)


1.18 Energy+'s documentation suggests using the outside dimensions for exterior surfaces, and centerline dimensions for interior surfaces. This produces fully connected geometry with an appropriate amount of floor area, zone volume, and thermal mass. When describing the geometry of building surfaces in EnergyPlus, all surfaces are a thin plane
without any thickness. The thickness property of the materials which are assigned to the
building surface are only used for heat conduction and thermal mass calculations. For most buildings, the difference
is small, and the user may use whatever dimensions are most convenient. If desired, zone volume and floor area may be
overridden by entering values in the Zone object. For buildings with very thick walls, such
as centuries-old masonry buildings, it is recommended that centerline dimensions be used for
all surfaces (exterior and interior) so that the model will have the correct amount of thermal
mass. 


QUESTION: when should atriums be modeled as a single zone as compared to multiple zones?

Common Pitfalls in creating zone geometry:
- when creating solids by extruding from closed curves, it is important to be certain that the curve does not cross or overlap itself. Otherwise, you will create a BREP with errors in its amount of surface area.


## 3. Define Zone Properties

## 4. Assign Climate and Run Simulation
## 5. Run the model
## 6. Load the results
## 7. Understand the results
## 8. Try a different strategy
## 9. Re-run the test to improve your design