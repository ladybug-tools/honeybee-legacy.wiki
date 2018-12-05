![s04_00_climate data_cropped](https://user-images.githubusercontent.com/44324576/49234839-1afd1500-f3f9-11e8-8e09-13b003d2fe75.png)
We now proceed to HoneyBee Single Zone Step 2. Simulation Setup. 

We will be running the simulation using the OpenStudio Engine, which is a cross-platform software for combining Radiance lighting simulations with Engery+ energy simulations. We will not be using the Radiance capabilities of the engine for this demonstration. 

The first step is to bring in climate data, exactly in Step 2.30. Drag a Ladybug-0-Ladybug Open EPW and STAT Weather Files component onto the canvas.

![s04_simulation setup_0000_step 0](https://user-images.githubusercontent.com/44324576/49236199-e8085080-f3fb-11e8-80c3-c862a69887b2.jpg)

Enter the URL containing the location of the weather data you would like to use, in this case we will use Van Nuys California: https://www.energyplus.net/weather-download/north_and_central_america_wmo_region_4/USA/CA/USA_CA_Van.Nuys.AP.722886_TMY3/all
![s04_simulation setup_0001_step 1](https://user-images.githubusercontent.com/44324576/49236206-eb9bd780-f3fb-11e8-8092-fd86ed3d5049.jpg)

The Honeybee-10-Honeybee_Generate EP Output component provides a list of the outputs we would like to request from the OpenStudio simulation. This is not a complete list of all available outputs through OpenStudio, for that look here: https://bigladdersoftware.com/epx/docs/8-3/input-output-reference/index.html. Alternatively, the Honeybee-10-Honeybee_Read Results Dictionary component can provide you with a list of all outputs after a simulation has been run. 
![s04_simulation setup_0002_step 2](https://user-images.githubusercontent.com/44324576/49236209-eccd0480-f3fb-11e8-80e0-461e95f5b30f.jpg)
