## Oh, hi, hello!
## Welcome to my GIS portfolio!

For better understanding:

WIWDD stands for What I Would've Done Differently

FF stands for fun fact

                                
 ### **1. Management of contaminated sites: a case study from a cemetery - February, 2023** ###

1. a. Location map 
![localização](https://user-images.githubusercontent.com/112784720/219955100-eac14d82-fdc2-4735-a2a9-53f7187909ce.png)

WIWDD: Increase the grid spacement, so the map would be less polluted without all the coordinates numbers put, mainly on the maps on the left of the map's legend.

1. b. Areas of influence 
![áreas de inflência](https://user-images.githubusercontent.com/112784720/219955095-9931297b-1dd9-4f21-858f-f3d013deb7e7.png)

WIWDD: Change the compass rose format; Center the grid coordinates.

FF: According to brazilian national environmental counsil, in the environmental impact assessment three areas should be considered: the directly affected, which corresponds to the own area of the enterprise, the directly influenced, which is usually considered as a circulus with a predefined radius - in this case = 200 meters - and the undirectly influenced, considered as the watershed where its installed.

1. c. Hydrography
![hidrologia](https://user-images.githubusercontent.com/112784720/219955098-ebe5885e-223d-419a-bae8-bec7f456dec2.png)

WIWDD: Add coordinates to the map on the right; Change the colour of the watershed's polygon, maybe something like a blue or a green; Add a point in the watershed's exutory.

FF: For this one I had to use some QGIS functions, as 'r.fill.dir' to fill the DEM voids, 'r.watershed' to extract the drainage direction's and the number of cells, 'r.water.outlet' to delimit the watershed, 'r.to.vect' to vectorize the basin, 'r.stream.extract' to extract the streams and the generalize command, with the snake algortihm, to smooth the water courses' drawing.

1. d. Level curves
![altimetria](https://user-images.githubusercontent.com/112784720/219955093-150ac794-bf0c-4605-b051-1ac060173176.png)

WIWDD: Add coordinates to the map on the right;

FF: Used the countour function, to extract the altitude from the DEM. 

1. e. Geology
![geologia](https://user-images.githubusercontent.com/112784720/219955097-6c509953-cde2-4481-9aba-951733d4a9e4.png)

WIWDD: Add coordinates to the map on the right - At this point you noticed that some maps are without the coordinates on the right map, well, this is the problem of ctrl+c and ctrl+v the map's impression layout; Change the colour scheme because it´s a geological map and earthy shades could've fitted better

FF: The Paranapanema and Chapecó's formation are very similar, because this area - and basically half of my state - is covered with a basaltic flow.

1. f. Hydrogeology
![unidades hidroestratigráficas](https://user-images.githubusercontent.com/112784720/219955090-2b984bc4-12e6-4c38-bd39-5715d8838684.png)

WIWDD: Add coordinates to the map on the right;

FF: Yes, in this area we're above the Guarani's aquifer, but here the afflorant unity is the Serra Geral. You gotta dig a little more deep to get there.

1. g. Wells registered on the brazilian informational system of underground water
![poços](https://user-images.githubusercontent.com/112784720/219955084-46786b00-b892-44e2-b2b5-298f3cdbbdde.png)

WIWDD: Change the grid spacement, so the coordinates could've been more well centered; Use another colour for the points representing the wells, something like a baby blue with a black contour, so it would be more on the theme; Put the coordinates on the map on the right; Maybe the map on the right shouldn't even be there, I don't know, it's not really adding something up and it´s not the first map from the project.

FF: The informational system where the wells data come from doesn't have all the wells from this area registered, because according to the locals there is another well between wells 5 and 6.

1. h. Hydraulic head and flow direction
![superficiepotenciomaetrica](https://user-images.githubusercontent.com/112784720/219955089-0f23714d-6ba2-4511-83de-6462eae19dcf.png)

WIWDD: This is one of my favourites, but I really needed more wells data to interpolate better the equipotential lines. Should have tried different methods too, because I only did with the IDW, but could've worked with kriging; Remove the 'buffered' entry from the maps legend.

FF: From the 6 wells in the area, only 4 presented static water level information.

1. i. Land use and occupation
![uso e ocupacao](https://user-images.githubusercontent.com/112784720/219955092-a95ece0b-797e-43e5-baa7-845b1e932b28.png)

WIWDD: Add coordinates to the map on the right; Cut the raster from use and soil occupation to fit the watershed area;

FF: Brazil has its territory all classified according to the use and soil occupation, which is a work executed by Mapbiomas Brasil, and it's even got historical series.

1. j. National forests in the area
![florestas](https://user-images.githubusercontent.com/112784720/219955096-b6089948-f8c8-4909-a718-580d0102257b.png)

WIWDD: Add coordinates to the map on the right; Center the main map;

1. k. Suggested monitoring wells
![poços de monitoramento](https://user-images.githubusercontent.com/112784720/219955103-e9b28fe9-8863-4ee4-ad5a-e374f39008f5.png)

WIWDD: Format the monitoring wells points to be better visualized on the map; Highlight/make bigger the flux lines, so it'd be more visible.

 ### **2. Degraded Area Recovery Plan - December, 2022** ###

2. a. Types of vegetation
![WhatsApp Image 2023-02-17 at 15 21 01 (1)](https://user-images.githubusercontent.com/112784720/219955023-f7af4c01-5e85-464b-b0c1-279ced558456.jpeg)

WIWDD: Differentiate the colors between the forest formations.

2.b Site division and deforestation demarkment
![WhatsApp Image 2023-02-17 at 15 21 01](https://user-images.githubusercontent.com/112784720/219955050-37e6a94a-fdc7-4886-ad0e-d7e80b43dec3.jpeg)
![localizacao](https://user-images.githubusercontent.com/112784720/219954898-b86d1824-7920-4ab6-8792-8b0f5d7ffd42.jpeg)

WYWDD: For these two maps, I should've done just one. If the transparency used to show the sattelite image of the second map were used in the first map, the location map, the site division and the deforestation demarkment could've been just one piece of information. Also, change the municipality colour on the map on the right, so it would be different from the neighboor's mincipalities.

2. c. Hydrographic regions
![hidrografia](https://user-images.githubusercontent.com/112784720/219954951-89a3f238-c82c-4d71-8a57-05a79753b289.jpeg)

WIWDD: Change the colour from the hydrographic region where the area is located.

2. d. Land use and occupattion
![WhatsApp Image 2023-03-16 at 10 57 42](https://user-images.githubusercontent.com/112784720/225640240-7b301b7c-2276-483f-9d66-8a22398a431f.jpeg)

FF: This is also one of my favourites, even though I'm not a huge fan of how pixelized the raster gets in such small areas.

### **3. Landfill project - June, 2022** ###

3. a. Topography in Caçador municipality 
![PLANIALTIMETRICO PNG](https://user-images.githubusercontent.com/112784720/212328099-ce23584c-f2e8-4c22-879b-904604a9023f.png)

WIWDD: Increase the space between level curves when extracting them from the DEM. 

3. b. Caçador municipality's location map 
![MAPA LOCALIZAÇÃO CAÇADOR PNG](https://user-images.githubusercontent.com/112784720/212327945-29207555-907b-4107-b4c3-267e29157114.png)

WIWDD: Drawn two lines connecting the municipality limits to the map with the state map, so it would have somenthing like a zoom effect. Also one of my favourites.

3. c. Caçador municipality's hydrograpy
![HIDRO PNG](https://user-images.githubusercontent.com/112784720/212327555-2a76785f-0ca3-4c22-ba3a-38afa06c9bd2.png)

WIWDD: Add satellite images.

3. d. Surface and groundwater monitoring wells in a landfill
![pocosdemonitoramento](https://user-images.githubusercontent.com/112784720/212327317-95e00c2a-9a7e-48e9-b667-a5c08ad266e3.png)

WIWDD: Use a tool on QGIS to linearize the drainage network, so it wouldn't be pixelized.

3. e. Landfill location in Caçador municipality
![localizacao aterro2](https://user-images.githubusercontent.com/112784720/212327090-5fb3b646-de77-4582-8022-940f93be7aaa.png)

WIWDD: Same suggestion made on the last map. Also, change the location map to visualize better where the landfill is on the municipality, because bascially is the only map on this project where the location is shown .

### **4. Vegetation and road pavimentation types in a municipality - August, 2021** ###

4. a. Vegetated areas in Guatambú municipality
![img29](https://user-images.githubusercontent.com/112784720/212326513-01dabac4-13eb-4b23-89b4-1fff7a813d8c.jpg)

WIWDD: Use the MapBiomas collection to quantify the vegetated areas, not just create polygons manually for every green formation.

4. b. Topography in Guatambú municipality 
![img22](https://user-images.githubusercontent.com/112784720/212326318-aec7ed0b-e252-4e63-9cb2-70ec54d4e997.jpg)

4. c. Types of Road Surfaces 
![img19](https://user-images.githubusercontent.com/112784720/212326102-717cbc0d-3053-4180-96bc-c935a6539f7f.jpg)

### **5. Population density in Santa Catarina state - August, 2021** ###
![densidade demorafica municipal sc_page-0001](https://user-images.githubusercontent.com/112784720/212324144-c8fef18e-c22c-410b-8ab7-d9297e96f234.jpg)