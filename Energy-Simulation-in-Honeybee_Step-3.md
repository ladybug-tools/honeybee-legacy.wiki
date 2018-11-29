## 2. Assign Zone Default Properties
The next step is assign properties to the geometry we have drawn, which will be our entry into both Grasshopper and Honeybee.It is beyond the scope of this guide to teach Grasshopper, but we wanted to offer a breif introduction for those who have knowledge of Rhino and are interested in Ladybug and Honeybee. Advanced users may want to skip ahead:

 - Step 2.00 is for those who have never used Grasshopper before. It offers a didactic example of the Grasshopper interface that will help for getting started in Honeybee.
- Step 2.30 is an entry-point for those who know Grasshopper, but are new to Honeybee.
- Step 2.40 is for those who know how to set up a Honeybee definition, and want to skip directly to assigning Zone Default Properties.

## Step 2.0 - Grasshopper Interface

STEP 2.00 - Grasshopper is a visual scripting language. It creates geometry exactly as Rhino creates geometry, except that Grasshopper uses lists of inputs instead of information entered by hand. For example, to define a line between two points in Rhino, you would type 'line' into Rhino's command line, and then provide two points. 
![202_grasshopper](https://user-images.githubusercontent.com/44324576/49101914-afd80500-f277-11e8-94aa-1774b9f9ae24.jpg)

To create the same line between two points in Grasshopper, you would create two lists of points in Grasshopper, place one point in each list, and then connect these lists with a 'line' component.
![205_grasshopper_interface](https://user-images.githubusercontent.com/44324576/49102500-46f18c80-f279-11e8-826f-ef1b23d084b1.png)

2.01 To create this definition from scratch, you will need to install Grasshopper. Then type 'Grasshopper' into the command line of Rhino to start Grasshopper. 
![206_grasshopper_cmd_line](https://user-images.githubusercontent.com/44324576/49103686-53c3af80-f27c-11e8-98b5-6d59251de1be.JPG)

2.02 This will activate the Grasshopper interface. The tabs at the top (Params, Maths, Sets, Vector, Curve, etc.), contain components that can be dragged into the beige gridded area below called the 'canvas'. Components are the building blocks for scripts, think of components like narrow-minded workers which can only do one extremely specific task. Grasshopper's tabs organize the available components according to the type of task they perform.
![207_grasshopper_cmd_line](https://user-images.githubusercontent.com/44324576/49116780-f68d2580-f29e-11e8-9e16-06e0622e8fcd.JPG)

2.03 Parameter components perform the task of accepting input from the designer, think of them like empty buckets that can be filled with information. To create a point parameter component, go to the Params tab, and look in the Geometry section for a component marked with an 'x' that displays 'Point' when you hover over it. Click and drag a point component onto the canvas. This will be the start of our line.
![208_grasshopper_cmd_line](https://user-images.githubusercontent.com/44324576/49116976-9185ff80-f29f-11e8-8135-317e1668c38f.JPG)

_Note on Appearance: Your components may have icons intead of 'Pt'. To change this go to Grasshopper's Display menu (top, middle) and select Draw Icons. Also, unless you have installed a plugin called Bifocals, the label that reads 'Point' above the point component will not be visible. We use Bifocals throughout this guide so that you can always see the name of the component type. If you would like to install Bifocals, it is available [here](https://www.food4rhino.com/app/bifocals)._


2.04 Repeat this step to create a second point parameter, for the end-point of the line.
![209_grasshopper](https://user-images.githubusercontent.com/44324576/49116783-f725bc00-f29e-11e8-90a8-48d6bf10e9e0.JPG)

2.05 Rename the first point by right-clicking on the point component in the canvas and typing 'Start Point' (without the quotation marks) in the first entry field. It is best practice to retain the parameter type in the name of the component, as in 'Start Point' or 'End Point', rather than simply 'Start', or 'End'. This is because components only accept specific types of data as input, and it's important to keep these data types seperate. A container for points can not accept curves, or surfaces, or boxes as input.
![210_grasshopper](https://user-images.githubusercontent.com/44324576/49116787-f7be5280-f29e-11e8-9964-2f000631d239.JPG)

2.06 The next step is to fill our Start Point 'bucket' with a point. Return to Rhino, draw two points, and then deselect everything by pressing ESC.
![212_grasshopper](https://user-images.githubusercontent.com/44324576/49103695-558d7300-f27c-11e8-8a17-c7c33cbd6baf.JPG)
_Note: Every piece of geometry in Rhino is created with a unique ID, visible in the Rhino properties tab under 'Details...'_

2.07 Then, open the Grasshopper canvas and right-click the middle of the Start Point component. Select 'Set One Point'.
![211_grasshopper](https://user-images.githubusercontent.com/44324576/49116788-f856e900-f29e-11e8-8693-37a53400b0e8.JPG)

2.08 This will bring up the Rhino interface, where you select one of the points you just drew. Grasshopper points appear as a red 'x' in Rhino by default.
![211a_rhino](https://user-images.githubusercontent.com/44324576/49116789-f856e900-f29e-11e8-847c-d3ff4850338c.JPG)
_Note 1: If a point in Rhino was already selected at the time you clicked 'Set One Point', Rhino may automatically choose that point and instantly return you to the Grasshopper canvas. Either way, the Start Point component should turn from orange to grey, indicating it is properly collecting data._

2.09 Next, repeat these steps for the End Point. Re-name the second point component to 'End Point'.
![213_grasshopper](https://user-images.githubusercontent.com/44324576/49116791-f9881600-f29e-11e8-8b84-a2a50190bffc.JPG)

2.10... and assign the second point from Rhino by right-clicking and pressing Set One Point.
![214_grasshopper](https://user-images.githubusercontent.com/44324576/49116792-fa20ac80-f29e-11e8-9bc8-a833fec793bf.JPG)

2.11 This will bring up the Rhino interface again. Select the second point you drew.
![215_rhino](https://user-images.githubusercontent.com/44324576/49116794-fa20ac80-f29e-11e8-8e23-d3aee454652e.JPG)

2.12 Connecting the two points will require a new type of component. Navigate to Grasshopper's Curve tab, go to the Primitive section, and drag a line component onto the canvnas.
![216a_grasshopper](https://user-images.githubusercontent.com/44324576/49117443-f8f07f00-f2a0-11e8-84bf-38ad6e431809.JPG)

2.13 Grasshopper always computes from left to right. The left side of components are for inputs, the right side is the resulting output. Connect the output of Start Point to the input of the Line Component marked A. This is done with a left-click and drag from the round knob of one component to the round knob of the opposite one. You can make the connection in either direction.
![217_grasshopper](https://user-images.githubusercontent.com/44324576/49116796-fab94300-f29e-11e8-8822-b7793b1fe592.JPG)

2.14 Make the second connection between the End Point and the Line component.
![218_grasshopper](https://user-images.githubusercontent.com/44324576/49116797-fab94300-f29e-11e8-91a6-302beaa6a4d6.JPG)

2.15 A red line should now appear between the two points in Rhino. This is only a preview, you will not be able to select the line in Rhino.
![219_grasshopper](https://user-images.githubusercontent.com/44324576/49116800-fab94300-f29e-11e8-8a79-568a0be092f5.JPG)

2.16 Thus far, we have simply reproduced a line in Rhino as a line in Grasshopper. However, this script for creating a line between two points can be modified to create multiple lines between multiple points. Draw six additional points in Rhino.
![220_grasshopper](https://user-images.githubusercontent.com/44324576/49116801-fb51d980-f29e-11e8-965a-cc3efcbd5cda.JPG)

2.17 Return to the Start Point component, right-click and select Set Multiple Points.
![221_grasshopper](https://user-images.githubusercontent.com/44324576/49116803-fbea7000-f29e-11e8-933b-e6dd6c0bee68.JPG)

2.18 Select the three points near the initial start point, and the initial start point itself. You may see a blue helper arrow, this shows the sequence of point selection. Observe that there is now a red line between each of these points, and our original end point.
![222_rhino](https://user-images.githubusercontent.com/44324576/49116806-fbea7000-f29e-11e8-9aff-7ad1f2a198fd.JPG)

2.19 This is because or initial Start Point 'bucket' now contains four points. We can view this list using the Panel Component, located in Grasshoppers Params tab, in the Input section. Drag a Panel onto the canvas.
![222a_rhino](https://user-images.githubusercontent.com/44324576/49118422-68b43900-f2a4-11e8-8f49-39c94158ae6a.JPG)

2.20 Connecting the output of our Start Point 'bucket' to the new Panel component displays the list of points contained in the Start Point component. We can see it contains four referenced points, numbered 0-3. A second panel shows that the End Point component contains just one referenced point.
![223_grasshopper](https://user-images.githubusercontent.com/44324576/49116808-fc830680-f29e-11e8-95b8-8308ef2e8896.JPG)

2.21 If we Set Multiple Points to the End Point component, we can see that the sequence in which the points were assigned is important for matching the Start Points to the End Points.
![225_rhino](https://user-images.githubusercontent.com/44324576/49116810-fc830680-f29e-11e8-9905-bfde408e5b32.JPG)

2.22 Now there are four points in the Start Point component, and four points in the End Point component.
![224_grasshopper](https://user-images.githubusercontent.com/44324576/49116809-fc830680-f29e-11e8-872f-381fa05c79d6.JPG)

2.23 Observe that this results in four lines from the Line component.
![226_grasshopper](https://user-images.githubusercontent.com/44324576/49116811-fd1b9d00-f29e-11e8-9273-7df137475017.JPG)

2.24 If we want to transfer these four lines back into Rhino, go to the Grasshopper Canvas, right-click on the Line component, and select Bake. This will create four line objects in the active layer of Rhino.
![227_grasshopper](https://user-images.githubusercontent.com/44324576/49119770-065e3700-f2aa-11e8-9c0f-d1388198ab2b.JPG)

2.25 The grasshopper preview can be turned on and off using these controls. The half green icon is particularly useful, because it will preview only comonents you have selected in the Grasshopper canvas. This is a good tool for checking that you referenced the geometry you intended to, and for quickly identifying problems or unexpected behavior.
![228_grasshopper preview jpg](https://user-images.githubusercontent.com/44324576/49161164-92af3f00-f328-11e8-82cd-22c3ce11826e.png)



This concludes the introduction to Grasshopper. You should now be familiar with the following:
1. How to create a simple Grasshopper script
2. How to reference geometry from Rhino in Grasshopper (2.07)
3. The idea of working with lists (2.20)
4. Grasshopper computes from left to right (2.13)
5. How to bake geometry from Grasshopper into Rhino (2.24)
6. Checking referenced geometry using Grasshopper's preview tools (2.25)

## Step 2.30 - Honeybee Interface

This section will cover how to build a very simple Honeybee script from scratch. It will start with a breif introduction to the Honeybee Interface, and also cover some of the basic conventions used in Honeybee scripts to make it easier for you to expand your knowledge by browsing through the library of components. 

The Honeybee interface arranges components by simulation type. 
Section 00 is primarily for defining zone geometry in energy simulations.
![s03_09_interface_honeybee primary components](https://user-images.githubusercontent.com/44324576/49173594-77522d00-f344-11e8-8b38-1faf1714ac00.png)

Section 02-04 are for daylighting. We will not use them in this tutorial.
![s03_09_interface_daylight](https://user-images.githubusercontent.com/44324576/49173589-76b99680-f344-11e8-84e5-aa729d9f1dc8.png)

Seciton 05-10 are for energy modeling in Energy+. They are the focus of this tutorial. 
![s03_09_interface_energy only](https://user-images.githubusercontent.com/44324576/49173915-47575980-f345-11e8-8abd-4b181702c279.png)

Section 11 components are for conduction simulations in THERM. We will not use them in this tutorial.
![s03_09_interface_therm](https://user-images.githubusercontent.com/44324576/49173595-77522d00-f344-11e8-8b87-9fe09ec4bec0.png)

Section 12 components update Honeybee, and Section 13 components are experimental or under development.
![s03_09_interface_export and under development](https://user-images.githubusercontent.com/44324576/49173592-77522d00-f344-11e8-8928-abd3b9476adf.png)


This tutorial on energy simulations through Energy+ will only use components from the Primary Section 00, Energy Sections 05, 06, 07, 08, 09, 10, and Update Section 12.
![s03_09_interface_energy simulation](https://user-images.githubusercontent.com/44324576/49173591-76b99680-f344-11e8-8a88-550f37222797.png)


The first step for creating any Honeybee script is to place the Honeybee component on the grasshopper canvas. This is important because this component contains several internal libraries that are necessary for nearly all other Honeybee components to function. Unlike most grasshopper scripts, it is not necessary to connect a wire beteween the Honeybee component and other components, simply placing it in the Grasshopper canvas activates the libraries. It is located on the 0 Honeybee | Honeybee tab, and dragging the Honeybee component onto the canvas is known as 'letting Honeybee fly'.
![s03_01_honeybee](https://user-images.githubusercontent.com/44324576/49170763-2d197d80-f33d-11e8-96fb-ca46f7fa79df.png)

Many Honeybee components work in tandem with Ladybug components, so we will also need to let Ladybug fly. Find the Ladybug Tab and look in Section 0 for the Ladybug component, and drag it onto the canvas.
![s03_02_ladybug](https://user-images.githubusercontent.com/44324576/49170767-2db21400-f33d-11e8-8269-ddf02cd3f166.png)

The next crucial step before we begin creating a simulation is to be sure that we have climate data upon which the simulation will be based. This requires an internet connection. To get started, find Ladybug Section 0 and drag Ladybug's Open EPW and STAT Weather File component to the canvas.
![s03_03_ladybug data](https://user-images.githubusercontent.com/44324576/49170768-2db21400-f33d-11e8-993e-66d13f1727ab.png)

This component will automatically downloas climate data from the internet once we provide it with a URL internet address. We will use a panel component to type the address into, so drag a panel onto the Grashopper canvas. 
![s03_04_panel](https://user-images.githubusercontent.com/44324576/49170769-2db21400-f33d-11e8-8461-b6c947b936a5.JPG)

Double-click the panel component and paste the following URL link inside, without spaces before or after. It is also important not to press ENTER after entering text into a panel component, because Grasshopper interprets ENTER as creating a second item in the panel's list of data. For clarification on lists of data, see Step 2.20.
- https://www.energyplus.net/weather-download/north_and_central_america_wmo_region_4/USA/CA/USA_CA_Van.Nuys.AP.722886_TMY3/all

This data is from the US Department of Energy, collected at the airport in Van Nuys, California. Hovering over the component provides more detail on finding weather data for other locations, or you can browse for weather data files and download them from the US Department of Energy here: https://www.energyplus.net/weather, and read about the data itself here: https://energyplus.net/weather/sources. 

![s03_04_panel_full](https://user-images.githubusercontent.com/44324576/49170770-2e4aaa80-f33d-11e8-9a83-fa2d5160dc66.JPG)
_Tip on panels: We will use panels to enter information frequently. Rather than dragging a panel into the canvas each time, simply double-click on the canvas and type '//' followed by the data you wish to enter into the panel._


 Connect the panel containing the weatherfile URL to the _weatherFileURL input of the Open EPW and STAT Weather Files component. You should notice that the Open EWP and STAT Weather Files component has turned from orange to grey, indicating that it has collected data without errors. 
![s03_06_panel_connected](https://user-images.githubusercontent.com/44324576/49170772-2ee34100-f33d-11e8-8a8f-07541ecf2991.JPG)

If you connect a panel to the epwFile output of Open EPW and STAT Weather Files component, and hover over the 'epwFile' text, you will see that Ladybug has downloaded an EPW file and saved it on your local drive. The default location is here: c:\ladybug\
![s03_06_panel_confirm](https://user-images.githubusercontent.com/44324576/49170771-2e4aaa80-f33d-11e8-86b7-4748521bbbbf.JPG)

Now that we have climate data, we will update Ladybug and Honeybee. Both Ladybug and Honeybee have components that automate this process, so lets drag an Update Ladybug component from Ladygub's Section 6, and the Update Honeybee Component from Honeybee's Section 12 onto the canvas. 
![s03_07_update components](https://user-images.githubusercontent.com/44324576/49170757-2be85080-f33d-11e8-91b9-de7f0277df1f.JPG)

These update components will not run automatically. They must be triggered using a boolean-toggle. Boolean data is a type of data with only two possible values, either True or False. It is useful for recording comparisons, or for recording the current state of a system. Is 1<2? True. Is 1>2? False. Does the user want me to run the update command now? False. How about when she changes the boolean toggle? True. It would be difficult to use numbers to record this information.

 A boolean toggle is an easy way to swtich between True and False inputs. When you create a toggle, the default position is False. When you double-click on the 'False' text of this component, you will change the output from False to True. If you double-click the 'True' text again, you will change it back from True to False. The Boolean Toggle component is available in the Input section of the Params tab.
 ![s03_08_boolean](https://user-images.githubusercontent.com/44324576/49170758-2be85080-f33d-11e8-89a0-7fd3216579cb.JPG)

Connect the Boolean Toggle to the _UpdateAllObjects terminals of both the Ladybug_Update Ladybug and Honeybee_Update Honeybee components.
![s03_08_boolean_connected](https://user-images.githubusercontent.com/44324576/49170759-2c80e700-f33d-11e8-9a7e-5d2c2fe5afe3.JPG)

You can see that this toggle is simply creating a list of data with a single item that reads False.  Using the toggle is identical to typing 'True' or 'False' (without the quotation marks) into a panel component, and connecting that to the_update AllObjects terminal. 
![s03_08_boolean_panel demo](https://user-images.githubusercontent.com/44324576/49170760-2c80e700-f33d-11e8-9523-08e54016aa78.JPG)

Boolean Toggles are the standard way that Honeybee and Ladybug offer users control over starting or running a large operation. In this case that operation is downloading and updating all the Honeybee and Ladybug components. That operation will begin as soon as the boolean toggle switches from False to True.
![s03_08_boolean_true](https://user-images.githubusercontent.com/44324576/49170762-2c80e700-f33d-11e8-84d8-fc7df5913e19.JPG)
_Note on Boolean Toggles: Once you have triggered an operation by changing a toggle from False to True, it is best practice to return the toggle to the False position. If the toggle remains in the True position when the Grasshopper file is saved, the update operation will run every time the file is opened._

One final note in this section is about a convention used throughout Honeybee for necessary inputs versus optional inputs. Necessary inputs are preceeded by an underscore, such as in __ updateAllObjects. This means that the component will not work unless the appropriate data is connected to this input terminal. As you can see sourceDirectory __ has a trailing underscore, indicating that this is an optional input. You can always learn more by hovering your mose over the component. To learn about inputs, hover over the left side of the component, to learn about the component itself hover over the center and to learn about the outputs, hover over the left side of the component.
![s03_convention](https://user-images.githubusercontent.com/44324576/49176714-c3ed3680-f34b-11e8-89fa-e4ef7c372b13.JPG)


This concludes the Honeybee Basics section. You should now be familiar with the following:
1. The layout of the Honeybee interface
2. The importance of letting Honeybee and Ladybug fly 
3. Entering information in a panel component
4. Downloading climate data
5. Using a boolean toggle to trigger a large operation
6. The _before or after_ convention for necessary vs optional inputs
7. Learning about components, inputs and outputs by hovering over them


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