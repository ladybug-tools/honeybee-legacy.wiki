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

