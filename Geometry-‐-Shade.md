

There are several ways of modeling shade in Honeybee. For static elements, the easiest is to simply model the geometry and load it into a Honeybee EP Context Surfaces component.

**2.00 - Review** The first is to simply draw context geometry, as we did when we added trees and shading elements to the Single Zone Model:
![005_single zone_shade overlay](https://user-images.githubusercontent.com/44324576/52411432-17ae9580-2adc-11e9-9cc8-1f8f78b200c5.jpg)

This geometry should be loaded into Honeybee EP Context Surfaces Component. 
![gh_03_shade](https://user-images.githubusercontent.com/44324576/52420174-d1fcc780-2af1-11e9-9689-ffb93bd7f946.png)
_Note these steps are explained more fully here: https://github.com/mostaphaRoudsari/honeybee/wiki/Iterating-to-improve-design_

**2.01** Now we can compare the effectiveness of shading parts of the house to the effectiveness of replacing the windows using two Energy Balance Diagrams:
![002_high-perf-window-vs-shading](https://user-images.githubusercontent.com/44324576/52420820-1472d400-2af3-11e9-8909-704d701f6b40.gif)

It's clear that the high performance window is more effective at reducing the solar heating component of the Energy Balance. 

This simulation probably over-estimates the effectiveness of the trees because they are modeled as completely solid. Creating a model in which these trees have leaves for only part of the year requires making a schedule. This process is covered in the Advanced Modeling section of this guide.