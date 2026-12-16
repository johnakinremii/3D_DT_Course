# Midterm Assignment – Answer Sheet

**Student name:** *John Akinremi* **Date:** *16/12/2026*

## 1. Decision Making

### 1.1 Your study case

**Study case:** *University of Twente campus, Enschede, around the ITC building (Hallenweg).*

**What is your Digital Twin goal?**

*A small 3D digital twin of the UT campus next to the ITC building. It helps the UT campus planner decide if one lawn next to ITC is a good place for a new building. It uses three indicators: building height, walking distance to the bus stop, and trees removed.*

**What questions can your Digital Twin answer?**

- *• Should the university build the new building on this lawn, build a changed version, or not build here?
•	Is the new building taller or lower than the buildings around it?
•	Can people walk to it easily from the bus stop?
•	How many trees must be removed?
*

**Who are your target audience and stakeholders?**

Add one row for each stakeholder.

| Stakeholder | Who are they? | What would make them happy? | What do they demand from a Digital Twin? | Geoinformation literacy (low / medium / high) | Domain knowledge of the theme (low / medium / high) |
|------------|------------|------------|------------|------------|------------|
| *UT campus planner* | *The UT campus planner (Campus & Facility Management).* | ** | *A clear answer to the question: build on this lawn, build a changed version, or not build here.* | *Height compared with the buildings around it, walking distance from the bus stop, trees removed, and a before and after view.* | *Medium: uses maps and plans, but is not a GIS specialist.* |

**Summary of the user requirements: what are the expected outcomes and measurements?**

*The planner needs to know three things: is the new building taller or lower than the buildings around it, can people walk to it easily from the bus stop, and how many trees must be removed. Height is hard to judge on a 2D map, and the planner needs a before and after view to show others..*

**How will you measure these outcomes?**

Define a few SMART indicators. Each indicator must be Specific, Measurable, Achievable, Realistic and Timely.

| Indicator name | Description | Unit of measurement | Frequency |
|------------------|------------------|------------------|------------------|
| *I1 Height difference* | *Is the new building taller or lower than its neighbours? Height of the new building compared with the roof height of the 2 nearest buildings.* | *m* | *Once for each building design, before the decision.* |
| *I2 Walking distance* | *Can people walk to it easily from the bus stop? Walking distance from the nearest bus stop to the building entrance, along footpaths.* | *m* | *Once for each building design, before the decision.* |
| *I3 Trees removed* | *How much green is lost? Number of trees removed.* | *Number of trees* | *Once for each building design, before the decision.* |


## 2. Collection and Interactions

### 2.1 Data needs

| Data needed | Purpose in the Digital Twin | Available? (yes / no / partly) | Open source or proprietary | Source and link | How you will collect or access it |
|------------|------------|------------|------------|------------|------------|
| *AHN terrain height* | *Terrain (turned into a terrain with TerreSculptor).* | *Yes.* | *Open (CC0, free to use).* | *PDOK (ahn.nl), https://www.ahn.nl.* | *Download as GeoTIFF.* |
| *3DBAG buildings* | *Existing campus buildings (LoD2) and their roof heights.* | *Yes.* | *Open (CC BY 4.0).* | *3dbag.nl, https://3dbag.nl.* | *Download as OBJ and GeoPackage.* |
| *Roads, footpaths, bus stops* | *Walking distance.* | *Yes.* | *Open (ODbL).* | *OpenStreetMap, https://www.openstreetmap.org.* | *Download in QGIS, save as GeoPackage.* |
| *New building model* | *The new building.* | *Yes.* | *My own work.* | *Blender.* | *Model in Blender (.blend).* |
| *Plot outline and indicator values* | *The plot and the indicators.* | *Yes.* | *My own work, based on the data above.* | *QGIS.* | *Draw and measure in QGIS (GeoPackage, CSV).* |
| *Trees, people and materials in the video* | *Before/after video.* | *Yes.* | *Twinmotion licence.* | *Twinmotion library.* | *Use in Twinmotion; share only the video and images, not the library files.* |
| *ITC Langezijds building BIM* | *ITC building.* | *Partly (on request).* | *Proprietary (restricted UT data).* | *ITC / UT (on request).* | *Ask ITC; not on GitHub, only described in final/data/README.md.* |
| *3D scene on the web* | *Service I provide.* | *Yes(I make it).* | *My own work, with credit to 3DBAG, AHN and OSM.* | *My own, hosted on Cesium ion.* | *Upload the model on the Cesium ion website (3D Tiles, public link).* |


## 3. Process and Analysis

### 3.1 How can the data interact with each other?

*•	The AHN terrain is the ground. The 3DBAG campus buildings and the new building stand on it.
•	The roof heights of the 2 nearest 3DBAG buildings are compared with the height of the new building.
•	The OSM footpaths connect the bus stop to the entrance of the new building, so the walking distance can be measured.
•	The new building’s footprint lies on the plot, so the trees inside it can be counted.
*

### 3.2 How can you process the data?

*1.	Download data: AHN, 3DBAG and OSM for the AOI.
2.	QGIS: cut the data to the AOI; draw the plot and the new building’s footprint.
3.	Indicators: read the heights of the 2 nearest buildings (I1), measure the walk from the bus stop (I2), count the trees on site (I3).
4.	TerreSculptor: make the terrain from AHN.
5.	Blender: add terrain, campus buildings and the new building.
6.	Twinmotion: make the before/after video.
7.	Cesium ion: upload the Blender model and share the link.
8.	Advice: put the three indicator values in a table and write the advice to the planner.
*

### 3.3 Flowchart

Show the relationships and processes that need to occur in your Digital Twin. Save an image in `figures/` or write the flowchart in [Mermaid](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams).


![University of Twente campus, Enschede, around the ITC building (Hallenweg)](figures/flowchart.png)



### 3.4 Methods and tools

| Step | Method | Tool | Why this choice? |
|------------------|------------------|------------------|------------------|
| *Prepare data, I1, I2* | *Cut the data to the AOI, draw the plot, read building heights (I1), measure the walking distance (I2).* | *QGIS.* | *No programming.* |
| *Terrain* | *Turn the AHN height file into a terrain for Blender.* | *TerreSculptor.* | *No programming.* |
| *3D scene* | *Put terrain, campus buildings and the new building together. A building that is missing is drawn from its footprint and extruded.* | *Blender.* | *No programming.* |
| *Video* | *Make the before/after video.* | *Twinmotion.* | *No programming.* |
| *Service* | *Upload the model and get a public link (OGC 3D Tiles).* | *Cesium ion.* | *No programming; opens in any browser.* |

## 4. Insights

### 4.1 UI mockup


![UI mockup of the Digital Twin](figures/ui-mockup.png)


### 4.2 User interaction and expected outcomes

**How does the user interact with the Digital Twin?**

*•	One screen in the browser: a 3D view of the campus with the new building in red.
•	Left: layers to switch on/off, and a switch between “Before” and “After”.
•	Right: the three indicator values, and the Twinmotion video.
*

**What are the expected outcomes?**

*Three indicator values (building height difference, walking distance to the bus stop, and trees removed) and a before and after view. With these, the planner can answer: “Should the university build the new building on this lawn, build a changed version, or not build here?”.*
