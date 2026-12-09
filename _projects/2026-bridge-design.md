---
layout: project
title: Bridge Design
description: Statics Portfolio Project
technologies:
  - N/a
featured: true  # change to true to always show this project on your home page
image: /assets/images/FBD.png
imagealt: FBD of Truss Design
---


The purpose of this design project is to develop a truss design for a new pedestrian bridge to be constructed in Ithaca. The bridge must span 12 meters with a width of two meters and truss heights between two and three meters. Additionally, it must be able to support a uniformly distributed pedestrian load equivalent to a 30-kilonewton total vertical load, with pin and roller supports and a factor of safety of at least 2.0. The truss must be rigid, planar, pin-jointed, composed entirely of straight members, and symmetrical about the bridge’s midpoint, with maximum vertical deflection of 25 millimeters.

The material chosen for the bridge trusses is ASTM-A36 structural steel. This material was selected for a variety of reasons. Primarily, ASTM-A36 is extremely popular for similar projects due to its strength, affordability, and ease in welding. In addition, similar varieties of structural steel have been commonly used in other bridge projects throughout the Ithaca and Tompkins County area, including on the prominent Thurston Avenue Bridge, thus preserving the aesthetic harmony of the area’s footbridges.

![Thurston Avenue Bridge]({{ "/assets/images/bridge.jpg" | relative_url }})

<b> Initial Design Concept </b>

![Initial Sketch]({{ "/assets/images/FBD.png" | relative_url }})

The initial design chosen for the trusses is deliberately quite simple, consisting entirely of three-meter members arranged into equilateral triangles to create a 12 meter long truss. This design was chosen for several reasons. First, this design includes no zero-force members, thus eliminating any unneeded material. In addition, by composing the truss of relatively few simple triangles, the construction of the bridge becomes much simpler, with fewer pins being required. Finally, the larger and more open design of the truss allows the bridge to blend better into the environment, allowing pedestrians to look out over the gorge.

<b> Calculation of Member Cross Sections </b>

The calculations below show how I arrived at the necessary cross-sectional area.

<object data="{{ '/assets/page.pdf' | relative_url }}" type="application/pdf" width="100%" height="800px">
</object>

Based on these calculations, solid structural steel members with a cross sectional area of 56 square millimeters will be used for all members of the truss. This will give the truss the necessary rigidity while also being slightly larger than the minimum member size needed for member <i>df </i> to have a factor of safety of two, which should allow the overall structure to have a factor of safety over two once weight is accounted for.

<b> Calculation of Weight and Verification of Factor of Safety </b>

<object data="{{ '/assets/also.pdf' | relative_url }}" type="application/pdf" width="100%" height="800px">
</object>

This calculation clearly shows that my truss design is capable of supporting its own weight along with the 15 kN applied load (half of the total, as two trusses comprise the footbridge). There are a few design weaknesses, however, chief among them that buckling of members in compression was not considered in this design, which is why it requires so little steel. In actuality, the members in compression would fail far before reaching yield due to buckling, and to account for this more material would be needed. Additionally, the large gaps created by the open truss design would require some manner of safety fencing or netting along the sides of the bridge to mitigate the fall risk.

![Final Sketch]({{ "/assets/images/final.png" | relative_url }})