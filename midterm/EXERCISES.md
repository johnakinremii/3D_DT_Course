# Exercises – Answer Sheet

### LIST OF EXERCISES

**Student name:** John Akinremi
**Date:** 16/12/2026

The exercises count for 5% of the final grade (results 2% + reflection 3%). Completing the other track as well gives a bonus of +2%.

## How to fill in this sheet

1. Choose **one** track and tick it below.
2. For each exercise in your track, give:
   - **Result:** one or two screenshots, an output file or a link that shows the exercise works.
   - **Reflection:** about half a page that answers the three questions.
3. Put your screenshots and output files in [`figures/track-a/`](figures/track-a/) or [`figures/track-b/`](figures/track-b/) and link or embed them with relative paths, e.g. `![Exercise 1](figures/track-a/ex1_result.png)`.
4. For the bonus, also fill in the section of the other track. Delete the section of a track you did not do.

## Chosen track

- [ ] **Track A – no programming:** the 5 initial exercises
- [ ] **Track B – advanced (programming needed):** cross-domain digital twin and sensor data integration
- [ ] **Bonus:** I completed both tracks

---

## Track A – no programming

### Exercise A1: Visualizing existing data

**Result**

![Exercise A1 result](figures/track-a/a1_result.png)

_Optional: link to an output file or online result._

**Reflection**

- **What did you do?**
  I downloaded terrain height data from AHN as a GeoTIFF, edited it and exported it as a terrain in TerreSculptor. I then downloaded buildings from 3DBAG as OBJ files and combined them with the terrain in Blender.
- **What did you struggle with, and how did you solve it?**
  No major struggle. It was my first time using TerreSculptor and Blender, so I followed the guide step by step.
- **How useful is it for your own digital twin? Will you use it in your final?**
  Very useful, and yes. My twin uses the same base: the AHN terrain and the 3DBAG buildings around the ITC building, put together in Blender.

### Exercise A2: QGIS to Blender

**Result**

![Exercise A2 result](figures/track-a/a2_result.png)

_Optional: link to an output file or online result._

**Reflection**

- **What did you do?**
  I created a new QGIS project, drew a feature on a map and exported it as a shapefile. I then imported the shapefile into Blender and adjusted it.
- **What did you struggle with, and how did you solve it?**
  No major struggle. Moving the shapefile from QGIS into Blender was new to me, so I followed the guide step by step and checked the result in Blender after the import.
- **How useful is it for your own digital twin? Will you use it in your final?**
  Very useful, and yes. I will draw the lawn and the new building's footprint in QGIS, bring them into Blender and extrude them. I can also extrude any campus building that is missing from 3DBAG.

### Exercise A3: 3D building in Blender

**Result**

![Exercise A3 result](figures/track-a/a3_result.png)

_Optional: link to an output file or online result._

**Reflection**

- **What did you do?**
  I learned the basic modelling tools in Blender, assigned materials to an object, checked the model, and built a building with these tools.
- **What did you struggle with, and how did you solve it?**
  In Blender I saved over my existing file instead of using "Save As", and I had no backup of the earlier version. I went back to the earlier stage, did the step again, saved it properly and kept a backup.
- **How useful is it for your own digital twin? Will you use it in your final?**
  Very useful, and yes. I will build the new building the same way: a 4-storey block with a flat roof and windows.

### Exercise A4: OSM to 3D model

**Result**

![Exercise A4 result](figures/track-a/a4_result.png)

_Optional: link to an output file or online result._

**Reflection**

- **What did you do?**
  I imported OSM data into QGIS, filtered it and exported the road network as shapefiles. I then imported the shapefiles into Blender and made a 3D road model.
- **What did you struggle with, and how did you solve it?**
  No major struggle. I followed the guide and checked the filter step again before exporting.
- **How useful is it for your own digital twin? Will you use it in your final?**
  Very useful, and yes. I will use OSM roads, footpaths and the bus stop to measure the walk from the bus stop to the new building and to show the roads in the 3D scene.

### Exercise A5: Twinmotion

**Result**

![Exercise A5 result](figures/track-a/a5_result.png)

_Optional: link to an output file or online result._

**Reflection**

- **What did you do?**
  I imported a landscape, the road network, the existing buildings and my own building into Twinmotion. I then set up a video, added details to the scene such as trees, water and exported the video.
- **What did you struggle with, and how did you solve it?**
  No major struggle. I followed the guide step by step and kept backups of my files, as I learned in exercise 3.
- **How useful is it for your own digital twin? Will you use it in your final?**
  Very useful, and yes. I will make the before and after video for the campus planner in Twinmotion: the same camera path without and with the new building.

---

## Track B – advanced

### Exercise B1: Cross-domain digital twin

**Result**

![Exercise B1 result](figures/track-b/b1_result.png)

_Optional: link to your code, an output file or an online result._

**Reflection**

- **What did you do?**
  _Your answer here._
- **What did you struggle with, and how did you solve it?**
  _Your answer here._
- **How useful is it for your own digital twin? Will you use it in your final?**
  _Your answer here._

### Exercise B2: Sensor data integration

**Result**

![Exercise B2 result](figures/track-b/b2_result.png)

_Optional: link to your code, an output file or an online result._

**Reflection**

- **What did you do?**
  _Your answer here._
- **What did you struggle with, and how did you solve it?**
  _Your answer here._
- **How useful is it for your own digital twin? Will you use it in your final?**
  _Your answer here._
