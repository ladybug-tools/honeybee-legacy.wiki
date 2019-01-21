Topic - Airflow Networks
- If you wanted to do due-diligence on zone to another-- for that they have an airflow network. That tells you how much resistance you have from one zone to another- depends on the size of the network. This is a coarse type of calculation in relationship to CFD. Honeybee + will have built-in networks, there are not built-in workflows yet. 
- CFD will be the highest restolution. If you want to do it with buoyancy-- and you want heat from a server room to flow from one room to another by itself. 
- You would not even need an airflow network to model server room- just the flow rate of the fan.
An airflow network is necessary- when you have an atrium-- pull air in from other zones and exhaust out the top. An airzone network cannot model bi-directional flow int he same time-step. https://bigladdersoftware.com/epx/docs/8-0/input-output-reference/page-029.html#airflow-network-example-files-included-in-the-installation
- Single-zone objects- if you have a single room that is open on one side. Buoyancy driven flow between indoor and outdoors. You can also model cross-ventilation with single zone. 
- A chimney that serves a single zone you can do that with a single zone object. 
- If you have a chimney that serves multiple zones, then you need an air flow network. You should never break up an atrium as several horizontal layers for zones. The problem is that you get very large temperatures between the bottom and the top, and energy + zones cannot do this well.
https://youtu.be/uv6KLbkvua8?t=164
- So the Energy + zones do not model vertical buffer zones well.
 
