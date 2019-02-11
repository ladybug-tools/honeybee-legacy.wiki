Schedules
- dont make analysis periods that run 'around' the year 
- no schedules with duplicate names
- use a name which describes both the object it is applied to and the length of time you expect. This makes it much easier to troubleshoot.
- from and to behavior - the output is identical if you say october to march versus march to october. Specify winter by creating a seperate analysis period that goes from november-newyear.
- recompute entire grasshopper canvas after changing the name of a schedule
- Use the convert schedule to values in order to graphically verify that you have created the schedule you intend. 
- Assign custom holidays 
- ensuring that holidays get run in the simulation 
- types of schedules / data types
- EPW national holidays 
- assigning schedules to zones
- searching for schedules 
- internalizing data on schedules you use often

- abbreviations for types of schedules
    - EQUIP - Equipment. A value between 0 and 1 representing the portion of the total equipment running at a given point in time. This amount is specified using the Honeybee_Set EnergyPlus Zone Loads component.
    - CLGSETP - cooling set point. A temperature. When the zone is above the temperature the cooling system to turn on, when it is below this temperature the cooling system will turn off.
    - HTGSETP - heating set point. A temperature. When the zone is above this temperature the heating system will turn off, and when the zone is below this temperature, the heating system will turn on.
    - OCC - occupancy. A value between 0 and 1 representing the the portion of total occupancy at a given point in time. The full occupancy is specified using the Honeybee_Set EnergyPlus Zone Loads component.
    - LIGHT - lighting. A value between 0 and 1 representing the portion of the total lighting load assigned using the Honeybee_Set EnergyPlus Zone Loads component.
    - INFIL - infiltration. A value between 0 and 1 representing the portion of infiltration rate specified in the Honeybee_Set EnergyPlus Zone Loads component.
    - SHW - Service Water Hot. This refers to the fraction of the water flow rate designated per zone. 
    - ACTIVITY - activity. A value measured in watts / person the average activity level per occupant. (The overall number of occupants is specified as a multiple of the occupancy schedule, and the number specified in the Honeybee_set Energy Plus Zone Loads component.)  

- HOSPITAL CRITICAL CLGSETP
- HOSPITAL CRITICAL CLGSETP DEFAULT SCHEDULE
- HOSPITAL CRITICAL CLGSETP SUMMER DESIGN DAY
- HOSPITAL CRITICAL CLGSETP WINTER DESIGN DAY
- HOSPITAL CRITICAL EQUIP
- HOSPITAL CRITICAL EQUIP DEFAULT SCHEDULE
- HOSPITAL CRITICAL EQUIP RULE 1 DAY SCHEDULE
- HOSPITAL CRITICAL EQUIP RULE 2 DAY SCHEDULE
- HOSPITAL CRITICAL EQUIP SUMMER DESIGN DAY
- HOSPITAL CRITICAL EQUIP WINTER DESIGN DAY
- HOSPITAL CRITICAL HTGSETP
- HOSPITAL CRITICAL HTGSETP DEFAULT SCHEDULE
- HOSPITAL CRITICAL HTGSETP SUMMER DESIGN DAY
- HOSPITAL CRITICAL HTGSETP WINTER DESIGN DAY
- HOSPITAL CRITICAL LIGHT
- HOSPITAL CRITICAL LIGHT DEFAULT SCHEDULE
- HOSPITAL CRITICAL LIGHT RULE 1 DAY SCHEDULE
- HOSPITAL CRITICAL LIGHT RULE 2 DAY SCHEDULE
- HOSPITAL CRITICAL LIGHT SUMMER DESIGN DAY
- HOSPITAL CRITICAL LIGHT WINTER DESIGN DAY
- HOSPITAL CRITICAL OCC
- HOSPITAL CRITICAL OCC DEFAULT SCHEDULE
- HOSPITAL CRITICAL OCC RULE 1 DAY SCHEDULE
- HOSPITAL CRITICAL OCC RULE 2 DAY SCHEDULE
- HOSPITAL CRITICAL OCC SUMMER DESIGN DAY
- HOSPITAL CRITICAL OCC WINTER DESIGN DAY



## NOTES

Table: Metabolic Rates for Various Activities

Activity|Activity Level W/Person EnergyPlus Schedule Value|Activity Level W/m2|met* ——–|————————————————-|———————|—– Resting Sleeping|72|40|0.7 Reclining|81|45|0.8 Seated, quiet|108|60|1 Standing, relaxed|126|70|1.2 Walking (on level surface) 3.2 km/h (0.9 m/s)|207|115|2 4.3 km/h (1.2 m/s)|270|150|2.6 6.4 km/h (1.8 m/s)|396|220|3.8 Office Activities Reading, seated|99|55|1 Writing|108|60|1 Typing|117|65|1.1 Filing, seated|126|70|1.2 Filing, standing|144|80|1.4 Walking about|180|100|1.7 Lifting/packing|216|120|2.1 Miscellaneous Occupational Activities Cooking|171 to 207|95 to 115|1.6 to 2.0 Housecleaning|207 to 360|115 to 200|2.0 to 3.4 Seated, heavy limb movement|234|130|2.2 Machine work| || sawing (table saw)|189|105|1.8 light (electrical industry)|207 to 252|115 to 140|2.0 to 2.4 heavy|423|235|4 Handling 50 kg bags|423|235|4 Pick and shovel work|423 to 504|235 to 280|4.0 to 4.8 Miscellaneous Leisure Activities Dancing, social|252 to 459|140 to 255|2.4 to 4.4 Calisthenics/exercise|315 to 423|175 to 235|3.0 to 4.0 Tennis, singles|378 to 486|210 to 270|3.6 to 4.0 Basketball|522 to 792|290 to 440|5.0 to 7.6 Wrestling, competitive|738 to 909|410 to 505|7.0 to 8.7

# 1.13.1.1.10 Field: Activity Level Schedule Name

This field is the name of the schedule that determines the amount of heat gain per person in the
zone under design conditions. This value is modified somewhat based on a correlation to account
for variations in space temperature. The schedule values may be any positive number and the units
for this parameter is Watts per person. This schedule represents the total heat gain per person
including convective, radiant, and latent. An internal algorithm is used to determine what fraction
of the total is sensible and what fraction is latent. Then, the sensible portion is divided into radiant and convective portions using the value specified for Fraction Radiant (above). See the Engineering Reference document for more details.
Values for activity level can range anywhere from approximately 100-150 Watts per person
for most office activities up to over 900 Watts per person for strenuous physical activities such
as competitive wrestling. The following table (Table 1.19) is based on Table 1.5 from the 2005
ASHRAE Handbook of Fundamentals, page 8.6. In addition to the information from the ASHRAE
HOF, there is an added column of values in W/Person such as necessary for the activity level
schedule values. This column uses the standard adult body surface area of 1.8 m2
to multiply the
activity levels in W/m2
that are used in the table. Warnings are produced when the activity level
schedule values fall outside normal ranges. Having too low or too high values can also skew thermal
comfort reporting values.