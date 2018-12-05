## 1.00 Creating Zone Geometry:
The Energy+ simulation engine has established conventions for creating zone geometry. This section shows how to describe a single-family house using a single zone, and how to describe the same house with a more nuanced multiple zone method. The first section focuses on creating zone geometry, and there are additional notes at the end which are required reading for creating multiple-zone models.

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




## 1.10 Requirements for Multiple-Zone Analysis:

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

<img src="https://user-images.githubusercontent.com/44324576/49518217-67839d00-f89e-11e8-9b63-e16b5618a9af.png" width="100" height="100" />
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

<img src="https://user-images.githubusercontent.com/44324576/49518217-67839d00-f89e-11e8-9b63-e16b5618a9af.png" width="100" height="100" />

QUESTION: when should atriums be modeled as a single zone as compared to multiple zones?

Common Pitfalls in creating zone geometry:
- when creating solids by extruding from closed curves, it is important to be certain that the curve does not cross or overlap itself. Otherwise, you will create a BREP with errors in its amount of surface area.