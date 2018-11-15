# What is Honeybee?

Honeybee is an interface that makes geometry modeled in Rhino accessible to experimentally validated simulation engines. In other words, Honeybee does not run simulations. Honeybee writes instructions for other software programs to run simulations. As of Nov, 2018 Honeybee has interfaces to four analysis engines: 1. Radiance for point-in-time lighting, 2. Daysim for lighting over time, 3. Energy+ for energy and resource consumption, and 4. Open Studio for integration of Radiance and Energy+. 

For more information see Our Story on Ladybug.tools website, or:
- Radiance Website
- Daysim Website
- Energy+ Website
- Open Studio Website

QUESTION:
Is the above description accurate?
I can see on the OUR STORY page that there are more engines in the works-- what's the status here?
You need to provide links to the four websites.

# What will this simulation tell me?

This is a walk-through of creating an energy model using Honeybee. It covers creating suitable geometry in Rhino, specifying doors, windows and materials, specifying climate data, and understanding the results returned from the simulation engine. 

The simulation can account for local climate (as measured by air temperature, humidity, direct and indirect solar radiation, wind speed), the conduction through the walls, solar gains through the windows, occupancy schedules of people, energy consumption from lighting, operation schedules of internal equipment, and the resource consumption of heating, ventilation and air-conditioning (HVAC) equipment. The simulation accounts for your specific geometry and the movement of the sun, but it does not provide levels of lighting inside the space. For daylighting simulations, refer to Honeybee for Daylighting. 

The specific metrics returned are as follows:

QUESTION: Are these assumptions accurate? What are all the metrics we can get out of these simulations? Ask Mostapha for help creating a list of all metrics.

Common reasons for energy modeling include:
- 1. Informing design
- 2. Forecasting energy use
- 3. Creating convincing arguments for design ideas
- 4. Building design intuition
- 5. Sensitivity analysis
- 6. Calculating payback periods for energy conservation measures (ECMs)
- 7. Code compliance
- 8. LEED BREAM or DGNB compliance

This guide is sufficient for the first five goals, but another guide will follow with procedures specific to calculating payback periods, creating code-compliant models, and creating LEED, BREAM or DNGB compliant models.

## Overview of Honeybee Energy Modeling Workflow
An energy model is based upon 3D zones. Each zone represents a thermally distinct space. So, building can be treated as a single zone, or it can be studied in more detail by treating each room as a separate zone. Honeybee has tools for creating these zones from geometry modeled in Rhino. Each zone is modeled a closed 3D shape, and Honeybee has tools for assigning thickness and material properties to each surface of a zone. Windows and doors are treated as sub-elements which 'belong' to a particular surface of a zone.

These zones are the unit of analysis for an energy model that will run in time-steps (10-minute interval) over a period of time (i.e an entire year). Honeybee has tools for assigning inputs for the simulation engine to iterate through these time-steps. For example, we can refer to climate data for simulating conditions outside the zone, like outdoor hourly air temperature measurements. We can also simulate conditions inside the zone using inputs like occupancy schedules or equipment schedules. It is also possible to specify how equipment will respond to these conditions, by for example specifying thermostat set points.

Once we have entered all the information we want to consider into Honeybee, we instruct Honeybee to 'run' the simulation. At this point, Honeybee sends the inputs described above as a set of instructions to the simulation engine. The simulation engine will then compute the results of these inputs and return the output to Honeybee. Honeybee has further tools to retreive specific metrics, visualize the energy balance of each zone, compare zones to each other, and to aggregate results from several zones.

## Step-by-step guide to Energy Modeling in Honeybee
1. Create geometry for zones in Rhino
2. Assign default properties to each zone
3. Change these properties to reflect your design intent
4. Assign a local climate 
5. Run the model
6. Load the results
7. Understand the results
8. Try a different strategy
9. Re-run the test to improve your design

## 1. Creating Zone Geometry:
The Energy+ simulation engine has established conventions for understanding zone geometry. Zones , often represtend by a box. A simple simulation treats an entire building as a single zone, but a more nuanced analysis will divide rooms in a building into separate zones. Double-height spaces and atriums can be treated as a single zone or as separate zones stacked on top of each other depending upon the questions you wish to answer. 

QUESTION: when should atriums be modeled as a single zone as compared to a single zone?



![03_geometric conventions](https://user-images.githubusercontent.com/44324576/48566964-5cbb9500-e8fc-11e8-84db-681355aa792f.jpg)
- Each zone will be represented by a closed solid in Rhino (also referred to as boundary representations, or BREPs to dinstinguish them from meshes). Examples of acceptable geometry are boxes created using the 'box' command, or solid extrusions created from closed curves. 
- The Energy+ convention for specifying windows is to use surfaces which are 1) co-planar with the wall 2) do not punch through the wall and 3) do not touch the corners of the walls

Common Pitfalls in creating zone geometry:
- when creating solids by extruding from closed curves, it is important to be certain that the curve does not cross or overlap itself. Otherwise, you will create a BREP with errors in its amount of surface area.

## 2. Assign Zone Default Properties

## 3. Refine Zone Properties

## 4. Assign Climate and Run Simulation
## 5. Run the model
## 6. Load the results
## 7. Understand the results
## 8. Try a different strategy
## 9. Re-run the test to improve your design

