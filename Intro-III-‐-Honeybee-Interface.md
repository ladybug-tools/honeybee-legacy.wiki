This section will cover how to build a very simple Honeybee script from scratch. It will start with a breif introduction to the Honeybee Interface, continue to create a basic Honeybee definition, and finally conclude with a list of conventions used in Honeybee scripts. This section should allow you to begin independently expanding your knowledge by browsing through the library of components.

## Honeybee Interface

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

As an example of how these groupings work, take the current tutorial on single-zone energy simulations through Energy+. It only uses components from Primary Section 00, the Energy Sections 05, 06, 07, 08, 09, 10, and Update Section 12. It does not use any components from sections 02-04 on daylighting, or Section 11 on THERM.
![s03_09_interface_energy simulation](https://user-images.githubusercontent.com/44324576/49173591-76b99680-f344-11e8-8a88-550f37222797.png)

### Locating Components in Honeybee
To help you locate components, we will start by referring to them using the Grasshopper tab name, section name or number, and component name. For example HoneyBee | 04 Energy Material | Honeybee_Energy Plus Window Material would mean that you need to look in the HoneyBee tab, under section 04 which is for specifying materials in energy simulations, and you would look for the name Honeybee_Energy Plus Window Material. You can also simply double-click in the canvas and type 'Energy Plus Window Material' (without the quotation marks), and select from the dynamic search list. 

If you encounter a component you do not recognize, there are a couple things you can do: 
- You can hover the mouse over the icon in the middle of the component to see the name of the component.
- If the component is outside Ladybug and Honeybee, you can also hold ctrl + alt at the same time to engage info mode. This shows the menu location of components already on the canvas. Unfortunately, for Ladybug and Honeybee, this will only point to the Python component. 
- A work-around for components within Ladybug and Honeybee is to double-click on a Ladybug or Honeybee component's icon itself, which will open the code inside. Scroll down to look for a line that starts with "ghenv.Component.SubCategory =" which will be followed with something like "07 | Energy | Schedule". This functions the same way as the address above, so in this case we know that the component is located in tab 7 on Energy, and is called Honeybee_Schedule.
- If you prefer to see names instead of icons, you can also enter the Display tab in Grasshopper's menu bar, and toggle Display Icons on or off, as this will display the name of the component instead of the icon.
- You can also double-click in the Grasshopper canvas and begin typing the name of a component to search through all of Grasshoppers Tabs. All Honeybee and Ladybug components start with either 'Honeybee' or 'Ladybug', so starting with one of those keywords is a way to search only within our plugins.
- Another helpful tool is the bifocals component, which creates a label above each component so that it is possible for you to see both the icon and the name of each component. The bifocals component is available on https://www.food4rhino.com/app/bifocals

## Creating a Honeybee Definition

The first step for creating any Honeybee script is _always_ to place the Honeybee component on the grasshopper canvas. This is important because this component contains several internal libraries that are necessary for nearly all other Honeybee components to function. Unlike most grasshopper scripts, it is not necessary to connect a wire beteween the Honeybee component and other components, simply placing it in the Grasshopper canvas activates the libraries. It is located on the 0 Honeybee | Honeybee tab, and dragging the Honeybee component onto the canvas is known as 'letting Honeybee fly'.
![s03_01_honeybee](https://user-images.githubusercontent.com/44324576/49170763-2d197d80-f33d-11e8-96fb-ca46f7fa79df.png)

Many Honeybee components work in tandem with Ladybug components, so we will _almost always_ need to let Ladybug fly too. Find the Ladybug Tab and look in Section 0 for the Ladybug component, and drag it onto the canvas.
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

## Honeybee Conventions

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