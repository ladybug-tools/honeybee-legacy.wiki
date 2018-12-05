![s04_00_climate data_cropped](https://user-images.githubusercontent.com/44324576/49234839-1afd1500-f3f9-11e8-8e09-13b003d2fe75.png)
We now proceed to HoneyBee Single Zone Step 2. Simulation Setup. 

We will be running the simulation using the OpenStudio Engine, which is a cross-platform software for combining Radiance lighting simulations with Engery+ energy simulations. We will not be using the Radiance capabilities of the engine for this demonstration. 

The first step is to bring in climate data, exactly in Step 2.30. Drag a Ladybug-0-Ladybug Open EPW and STAT Weather Files component onto the canvas.

![s04_simulation setup_0000_step 0](https://user-images.githubusercontent.com/44324576/49236199-e8085080-f3fb-11e8-80c3-c862a69887b2.jpg)

Enter the URL containing the location of the weather data you would like to use, in this case we will use Van Nuys California: https://www.energyplus.net/weather-download/north_and_central_america_wmo_region_4/USA/CA/USA_CA_Van.Nuys.AP.722886_TMY3/all
![s04_simulation setup_0001_step 1](https://user-images.githubusercontent.com/44324576/49236206-eb9bd780-f3fb-11e8-8092-fd86ed3d5049.jpg)

The Honeybee-10-Honeybee_Generate EP Output component provides a list of the outputs we would like to request from the OpenStudio simulation. This is not a complete list of all available outputs through OpenStudio, for that look here: https://bigladdersoftware.com/epx/docs/8-3/input-output-reference/index.html. Alternatively, the Honeybee-10-Honeybee_Read Results Dictionary component can provide you with a list of all outputs after a simulation has been run. 
![s04_simulation setup_0002_step 2](https://user-images.githubusercontent.com/44324576/49236209-eccd0480-f3fb-11e8-80e0-461e95f5b30f.jpg)

Step 3. Running the Simulation
The next step of the process is collecting the information we have entered thus far to run our first energy simulation.
![s04_00_connection to open studio_crop](https://user-images.githubusercontent.com/44324576/49238365-8d252800-f400-11e8-8545-6dc35671295c.png)



The key component for this process is the Honeybee-10-Honeybee_Run Energy Simulation component, which collects all the inputs we prepared, fills in the blanks with default values, and prepares a set of instructions for the OpenStudio simulation engine. This set of instructions is saved in the form of an OSM file. After we have run the simulation, we will show you what an OSM file looks like.
![05_00_run simulation_cropped_0000_step 1](https://user-images.githubusercontent.com/44324576/49255094-48fb4d00-f42b-11e8-8688-ae2a2edd2151.jpg)

_Note on versions: Do not confuse the Honeybee_Export to OpenStudio with the out-dated Honeybee_Run Energy Simulation component! The OpenStudio component does everything the old component does and more._
![05_verions](https://user-images.githubusercontent.com/44324576/49256977-0fc5db80-f431-11e8-8448-498c69de5edd.png)

Connect the EPW Weather File from Step 2 to the Honeybee_Export to OpenStudio component.
![05_00_run simulation_cropped_0001_step 2](https://user-images.githubusercontent.com/44324576/49255095-48fb4d00-f42b-11e8-9c1f-9e8a38c34bdf.jpg)

Connect the Zones that have Windows as 'children' from Step 1.
![05_00_run simulation_cropped_0002_step 3](https://user-images.githubusercontent.com/44324576/49255096-48fb4d00-f42b-11e8-8616-ee7069e71280.jpg)

Connect the list of desired simulation outputs from Step 2.
![05_00_run simulation_cropped_0003_step 4](https://user-images.githubusercontent.com/44324576/49255097-48fb4d00-f42b-11e8-81bd-673f3fe42ae1.jpg)

We will need a boolean toggle, but don't change it to True just yet! We will use the same boolean toggle to tell Honeybee that we'd like to save a copy of the OSM file that contains all the settings for our simulation.
![05_00_run simulation_cropped_0004_step 5](https://user-images.githubusercontent.com/44324576/49255099-48fb4d00-f42b-11e8-8d2d-d30d6dd81454.jpg)

We will also specify a name for the simulation output file. This makes it possible to save the output instead of over-writing it each time. In this case, we name the file LAHouse.
![05_00_run simulation_cropped_0004_step 5 5](https://user-images.githubusercontent.com/44324576/49256165-6bdb3080-f42e-11e8-8689-ef2a619ef127.jpg)

Finally, change the boolean toggle to True to run the simulation. This may take several minutes, depending on the processing power of your computer.
![05_00_run simulation_cropped_0005_step 6](https://user-images.githubusercontent.com/44324576/49255100-4993e380-f42b-11e8-8d05-bcab2c6967da.jpg)

As we promised in step one, you can n ow view the set of instructions and settings Honeybee sent to OpenStudio. These are contained in the OSM file, which you can find by connecting a panel to the osmFileAddress output.
![05_00_run simulation_cropped_0005_step 7 osm](https://user-images.githubusercontent.com/44324576/49258081-7dbfd200-f434-11e8-8833-1bc4e751f845.jpg)


Here is a portion of the OSM file. Note that Honeybee has filled in many of the default settings. For example, we have not yet set an analysis period, but the Begin Month of the simulation is 1 (January), and the End Month is 12 (December). If you open the file on your computer, you will see it is quite long, but this gives you an idea of this process.
![osm file sample](https://user-images.githubusercontent.com/44324576/49251487-befab680-f421-11e8-8553-f94d9c21fa92.JPG)

Our main concern, however is the resultFile, which comes in the form of a .csv document, or comma separated values document. This format is commonly used for Excel spreadsheets, and next we will go through the process of parsing this spreasheet to get the information we need to create an Energy Balance diagram in Step 5.

## Step 5. Creating an Energy Balance Diagram

Beginning with the result file from Step 4, we want to visualize the output into an Energy Balance Diagram.
![energy balance diagram_0000_step 0](https://user-images.githubusercontent.com/44324576/49261762-d8145f00-f443-11e8-975a-008cede152bb.jpg)

The result file is a huge comma separated values document, so we use a Honeybee-10-Honeybee_Read EP Results component to separate out each of the simulation results we are interested in visualizing.
![energy balance diagram_0001_step 1](https://user-images.githubusercontent.com/44324576/49261765-d8145f00-f443-11e8-86a5-7b3ae9944bf7.jpg)

You can see that each of these results is a list containing 8767 values. The first seven items in this list are the 0) the key, 1) the location, 2) the data type, 3) the units, 4) the frequency, 5) the start date (Month, Day, Hour), and 6) the end date (Month, Day,Hour). The remaining 8760 items are for each hour of the year. 
![energy balance diagram_0002_step 1_annotated](https://user-images.githubusercontent.com/44324576/49261766-d8145f00-f443-11e8-9266-c71de5ba6e1e.jpg)

These hourly results are all compiled in the Honeybee_Construct Energy Balance component.
![energy balance diagram_0003_step 2](https://user-images.githubusercontent.com/44324576/49261768-d8acf580-f443-11e8-8391-aec7d34d67bf.jpg)

Which also requires the zones we created in step 2 in order to match these itmes to the zones of interest.
![energy balance diagram_0004_step 3](https://user-images.githubusercontent.com/44324576/49261771-d8acf580-f443-11e8-9cc0-5fc342c1da95.jpg)

Althought we have the zones, and we have the overall amount of heat moving in and out of the building, we do not yet have the information necessary to identify the contributions of individual zone surfaces. For this, we need the Honeybee-10-Honeybee_Read EP Surface Results component.
![energy balance diagram_0006_step 4](https://user-images.githubusercontent.com/44324576/49261774-d8acf580-f443-11e8-863d-a4e55aac2d39.jpg)

To describe what this component is doing, we are going to use the Param Viewer component (available in the utilities section of the Params tab). Connect one Param Viewer to the FlrNormBalWStorage output of the Honeybee)Construct Energy Balance component. Connect another to the cooling output stream of the Honeybee_Read EP Results component. 

The Param viewer tells us how many lists are contained in a data stream, and how many items are in each list. We can see that the cooling hourly data is a single list of 8676 values. However, the output of the Honeybee_Construct Energy Balance component contains ten lists with 8767 values each. These lists collect all the other lists into a list of lists. These ten lists represent 0) Heating, 1) Solar, 2) Equipment, 3) Lighting, 4) People, 5) Infiltration, 6) Mechanical Ventilation, 7) Opaque Conduction, 8) Cooling, and 9) Storage. Notice these are numbered starting at 0, this is a convention in most coding languages.
![energy balance diagram_0005_step 4_annotated](https://user-images.githubusercontent.com/44324576/49263166-a69e9200-f449-11e8-88b0-c15e63230cfc.jpg)

To visualize the data on a monthly basis instead of a daily basis, we will use the Ladybug_Average Data component to make the conversion.
![energy balance diagram_0007_step 5](https://user-images.githubusercontent.com/44324576/49261775-d9458c00-f443-11e8-8595-23a481ea0037.jpg)

Observe that each of the lists that once contained 8767 values now contain just 19 values each. (7 for information about the data + 12 for each month of the year)
![energy balance diagram_0008_step 5_annotated](https://user-images.githubusercontent.com/44324576/49261776-d9458c00-f443-11e8-9854-808b08799e80.jpg)

Finally, we have the data in the right format for a monthly bar chart. Drag a Ladybug_Monthly Bar Chart component onto the canvas.
![energy balance diagram_0009_step 6](https://user-images.githubusercontent.com/44324576/49261778-db0f4f80-f443-11e8-85a7-5c23426152b2.jpg)

Use a boolean toggle in the True position to stack the values on the chart.
![energy balance diagram_0010_step 7](https://user-images.githubusercontent.com/44324576/49261780-dba7e600-f443-11e8-97c4-a5a47859f3c8.jpg)

Use a Panel to label the Y Axis with 'Energy Intensity (kWh/m2)'.
![energy balance diagram_0011_step 8](https://user-images.githubusercontent.com/44324576/49261782-dcd91300-f443-11e8-8a6e-919ae8e2ebdc.jpg)

Use another Panel to set the base point of the chart to (70,0,0).
![energy balance diagram_0012_step 9](https://user-images.githubusercontent.com/44324576/49261783-dcd91300-f443-11e8-8a86-082c5c429e30.jpg)

Finally, we will adjust the color of the chart using a Ladybug_Legend Parameters component.
![energy balance diagram_0013_step 10](https://user-images.githubusercontent.com/44324576/49261784-dd71a980-f443-11e8-96b5-0518d14ca523.jpg)

We'll take item 19 of the Ladybug Gradient library, which has been designed for Energy Balance visualizations.
![energy balance diagram_0014_step 11](https://user-images.githubusercontent.com/44324576/49261785-dd71a980-f443-11e8-8240-763c8213bf08.jpg)

Rhino's modeling space should now contain an Energy Balance Chart.
![energy balance diagram](https://user-images.githubusercontent.com/44324576/49264216-b0c28f80-f44d-11e8-9cfd-f0d9a04d6e02.jpg)

As a demonstration, try disconnecting the wire highlighted in red below. This will remove the surface calculations from the Energy Balance Diagram.
![energy balance diagram_0014_step 12_storage](https://user-images.githubusercontent.com/44324576/49264180-883a9580-f44d-11e8-8198-640cb9f03d64.jpg)

Observe that the storage component of the Energy Balance Diagram is significant now. This storage component refers to energy stored in the building's mass. If you have input all of the terms of your Energy Balance into the Honeybee_Construct Energy Balance component, the storage term should be very small compared to the other terms. This storage term is a good way of checking whether all of your energy balance terms are accounted for.

![energy balance diagram_storage](https://user-images.githubusercontent.com/44324576/49264238-c9cb4080-f44d-11e8-9461-aa8ab38956fc.jpg)

This concludes the section on creating a single-zone energy model. 

You should now feel comfortable with the following:
1. Creating Honeybee Zones with Windows
2. Inputting climate data with Ladybug
3. Specifying desired outputs for OpenStudio 
4. The role of an OSM file as Honeybee communicates with OpenStudio
4. How to read the data the result file produces
5. How to convert hourly data to monthly averaged data
6. How to create an Energy Balance diagram
