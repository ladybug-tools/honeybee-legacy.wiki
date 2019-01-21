## 2. Assign Zone Default Properties
The next step is assign properties to the geometry we have drawn, which will be our entry into both Grasshopper and Honeybee.It is beyond the scope of this guide to teach Grasshopper, but we wanted to offer a breif introduction for those who have knowledge of Rhino and are interested in Ladybug and Honeybee. Advanced users may want to skip ahead:

 - Step 2.00 is for those who have never used Grasshopper before. It offers a didactic example of the Grasshopper interface that will help for getting started in Honeybee.
- Step 2.30 is an entry-point for those who know Grasshopper, but are new to Honeybee.
- Step 2.40 is for those who know how to set up a Honeybee definition, and want to skip directly to assigning Zone Default Properties.



## Step 2.2 - Assigning Zone Default Properties

Assignign Zone Default Properties is the first of several steps necessary for running a simulation. Here is an overveiw of the entire process, we are on Step 1. 
![s03_10_test](https://user-images.githubusercontent.com/44324576/49185698-d161eb00-f362-11e8-880d-533969b4536b.png)


A few conventions for this guide:
- Each step of the process will be grouped and labeled as such.
- All inputs for a process will be located on the left side of a step in the process.
- All boolean toggles which trigger a large calculation will be marked with a red group, to distinguish them from boolean toggles which simply change settings.
- Whenever possible, the script will read from top left to bottom right. 
- We will be using the bifocals component, so it is possible for you to see both the icon of each component, and the generic component name labeled above.
- To help you locate components, the first time we use a component, we will provide the Grasshopper tab name, section name or number, and component name separated by hyphens in parenthesis. For example (HoneyBee-00-Honeybee_Honeybee) would mean that you need to look in the HoneyBee tab, under section 00, and look for a component called Honeybee_Honeybee. As you become more confident, you can simply double-click in the canvas and type Honeybee_Honeybee, and select from the dynamic search list.


Here is an preview of the script for creating Honeybee Zones with default settings:
![step 1](https://user-images.githubusercontent.com/44324576/49185982-885e6680-f363-11e8-879c-2dffd142e802.png)
First we create the Honeybee zones with default properties from the zone masses, and then we apply the windows as children to those zones.


First we create a geometry component, and label it House Zone. We then place the zone geometry constructed according to the guidelines in Step 1 into this component. 
![s03_10_assign default zones__0000_step 1](https://user-images.githubusercontent.com/44324576/49189563-1e4bbe80-f36f-11e8-8537-193ce899aa3a.jpg)

Here is an image of the zone which is loaded into this Geometry component, overlayed on top of the model context it represents.
![005_single zone_overlay](https://user-images.githubusercontent.com/44324576/49190883-7df89880-f374-11e8-940b-a95f99c58fad.jpg)


The Honeybee Masses to Zones component converts the zone geometry into a zone which can be imported into Energy+. As is apparent from the '__' in front of zone Masses and createHBZones, the only two required inputs for this are the zone masses and a boolean toggle to trigger the creation. 
We only have one zone in this case, so we will save zone naming for a later example with multiple zones.

![s03_10_assign default zones__0001_step 2](https://user-images.githubusercontent.com/44324576/49189556-1db32800-f36f-11e8-8f03-f982dafb3d43.jpg)

Honeybee has a library of default settings for Energy+ models that we can choose from. The Honeybee bldgPrograms component allows you to choose from a list of very generic programs. The Honeybee_ListZonePrograms offers a more detailed list of room types within each of these programs, that each correspond to a set of default settings and schedules for simulation. The Honeybee_Item Selector allows you to choose one of these sub-programs to connect to the Masses2Zones input for zoneProgram.
![s03_10_assign default zones__0002_step 3](https://user-images.githubusercontent.com/44324576/49189557-1db32800-f36f-11e8-8dde-ff6e9af4d48b.jpg)

When a boolean toggle set to True is connected to the create Honeybee Zones input, the Mass2Zones component searches the Energy+ library of default settings for a room type of 'Apartment' within the Building Type of 'MidriseApartment' and applies those schedules to the zone geometry attached to the component. This is a good example of why it is important to have the Honeybee component flying. The Mass2Zones component does not contain all of these default libraries itself, it searches through libraries contained in the Honeybee component and applies the appropriate settings.

![s03_10_assign default zones__0003_step 4](https://user-images.githubusercontent.com/44324576/49189558-1db32800-f36f-11e8-9189-50b314eae95b.jpg)

Once zones are created, apply windows as children to the zone. This is done using the Honeybee Add Glazing component (Honeybee-00-Honeybee_addHBGlz). 
![s03_10_assign default zones__0004_step 5](https://user-images.githubusercontent.com/44324576/49189559-1db32800-f36f-11e8-81e2-1f3937621c17.jpg)

Create another Geometry component, select the windows modeled in Step 1.12, and connect it to the _childSurfacese input terminal. As you can see, it is also possible to name these windows and provide construction details and Radiance Material for the windows. 
![s03_10_assign default zones__0005_step 6](https://user-images.githubusercontent.com/44324576/49189560-1e4bbe80-f36f-11e8-9ff4-e52bf5159263.jpg)

Here are the windows loaded into the House Windows goemetry component, with context underlay.
![005_single zone_windows overlay](https://user-images.githubusercontent.com/44324576/49191006-1c84f980-f375-11e8-8713-84436b457bd1.jpg)


The zones have now been created with default settings and windows. It is time to move on to Step 4. Assigning Climate Data and Selecting Simulation Output. 
 ![s03_10_test](https://user-images.githubusercontent.com/44324576/49185698-d161eb00-f362-11e8-880d-533969b4536b.png)