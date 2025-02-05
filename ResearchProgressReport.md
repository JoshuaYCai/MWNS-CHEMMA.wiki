

------------------------------------------------ RESEARCH PROGRESS REPORT 1 ------------------------------------------------


        Week: 3
        Commit: 18th Jan 2025
        Aim to upload deliverables by 15th Jan 2025

        "MWNS KNOW YOUR DATA"

### Results:

1. Explored the structure of MWNS dataset
    Platform: RStudio IDE
2. Using R, iteratively created png images for each parameter for each river.
    Image: MWNS-CHEMMA/dataExploration/image
    Script: dataExploration/Rscript/MWNSdataExploration.R
    Total number of images: 598
3. Located Monitoring Station through coordinates. See MWNS-CHEMMA/dataExploration/image/GIS/MWNS_mntStation.PNG
    Platform: QGIS

### Findings:

1. Inital RStudio IDE setup took some time.
2. It seems there was probably a major, serious pollution event for Big Creek in the late 2019, where several parameters show abrupt concentration increases （i.e. silver, cadnium, nickle, etc)
3. Not all parameters are monitored throughout the duration of the program. Some watershed has very few datapoints (e.g. temperature for Larches Creek)

### Next:

1. Finish data exploration (MWNSdataExploration.R)
2. Find out the if seasonal trends exist, if so how
3. Find out what's going on with the concentration spike for Big Creek (late 2019 event)
4. Explore statistics for each river
5. Explore if correlations exist for any pair of rivers
6. Probe concentration trends for parameters that are likely 

        Week 3
        Commit: 22nd Jan 2025
        Update before meeting with advisor

        "SEASONAL TREND"

### Results:

1. Produced on jpeg image that shows variation of all parameters of all rivers throughtout the seasonal cycle. See seasonal_trends.png

### Findings:

1. KKUT (potassium), NNOTUR (nitrate total), ZIUT (zinc), VVUT (vanadium), TIUT (titanium), CAUT (calcium), CLIDUR (chloride) have higher varaition in summer.
2. River waters were harder as HARDT (hardness) for some rivers
3. Generally, rivers are varying in turbidity during winter-spring phase, i.e. some rivers might be more turbid during winter-spring phase (higher variation in TRUB)


***

------------------------------------------------ RESEARCH PROGRESS REPORT 2 ------------------------------------------------


        Week: 5
        Commit: 1st Feb 2025
        Aim to upload deliverables by 29th Jan 2025

        "PROBE MWNS DATA"

### Reference:

1. Biological Manipulation of Lake Erie and its Ecosystem

![image](https://github.com/user-attachments/assets/8399a2d5-72cd-45fe-be13-49d57ec394bd)

https://storymaps.arcgis.com/stories/94b4c7b8f46e4ad3ab22b7d7da557a02


2. NASA satellite imagery of Lake Erie's algal bloom issue

![Lake Erie eutrophication](https://eoimages.gsfc.nasa.gov/images/imagerecords/77000/77506/erie_tmo_2012081_lrg.jpg)
March 21, 2012
https://www.earthobservatory.nasa.gov/images/77506/lake-erie-stirred-up


### Results:

1. Created "01-29-Task1.1.R" to find out how many samples per site per parameter. Deliverable: 

![sample_counts_big_creek](https://github.com/user-attachments/assets/a20be2b9-6c70-43c9-a471-7f0faa90cd2f)
![sample_counts_gage_creek](https://github.com/user-attachments/assets/9c5d320a-849d-4e87-bd07-4996d701e570)
![sample_counts_garvey_creek](https://github.com/user-attachments/assets/8fb1384b-79a4-4280-abb6-d4ef8ca46d3d)
![sample_counts_larches_creek](https://github.com/user-attachments/assets/88b34318-525e-4b78-b473-cdcb4aeb1fa0)
![sample_counts_little_ausable](https://github.com/user-attachments/assets/4d2e8f92-f530-42b1-bbb6-4bcfddc34257)
![sample_counts_nanticoke_creek](https://github.com/user-attachments/assets/d8310811-1c09-4600-8d07-d4e4d5192cb8)
![sample_counts_nissouri_creek](https://github.com/user-attachments/assets/25e0ff5e-0fe2-4c89-9210-08a1f956940e)
![sample_counts_north_creek](https://github.com/user-attachments/assets/06779d1a-fcd3-486c-8115-1df8c7fd5dab)
![sample_counts_north_maitland](https://github.com/user-attachments/assets/59f65c87-4532-4e8c-9097-b6ad8035cd3f)
![sample_counts_smith_creek](https://github.com/user-attachments/assets/312de977-70b3-4861-b03f-9117065cda3a)
![sample_counts_venison_creek](https://github.com/user-attachments/assets/f51d07c0-a0b8-4725-bed9-e2575e902c47)

2. Created "01-29-Task1.1.R" to find out how many samples per site per parameter _per season_. Deliverable: 

![seasonal_sample_counts_AGUT](https://github.com/user-attachments/assets/86b8f9f5-070b-4947-9da9-4924f0846195)


### Findings:

1. PPUT has the highest amount of samples across the board (all 11 sites).
2. Other parameters have similar amount of samples.

3. It seems MOECP is very concerned about P concentration for below reasons:
3.1 Eutrophicaion: P is the key nutrient
3.2 P source: agricultural runoff, urban runoff, industrial discharge (not much), natural sources (less likely for Lake Erie)
3.3 Environmental and health impacts: water quality degradation (water treatment cost), biodiversity loss, economic loss (tourism, fishery)
3.4 Regulatory focus: guideline limits
3.5 P is also highly variable due to seasonal cycle, weather events and anthropogenic activities

4. Nitrogen (N) imporant but not as concerning as P
4.1 N is also essential nutrient (protein, chlorophyll, DNA)
4.2 Forms: nitrate (NO3 -), ammonium (NH4 +), nitrite (NO2 -), total N (TN)
4.3 Impacts: eutrophication, drinking water contamination (methemoglobinemia), acidification
4.4 Sources: agricultural runoff, wastewater treatment plants, atm deposition (NOx from fossil fuel exhaust pipe), natural sources (decomposition)

5. Sulphur (S) important but not as concerning as P
5.1 S is essential for synthesis of amino acid and protein
5.2 Forms: sulphate (SO4 2-)， hydrogen sulphide (H2S) from anaerobic condition (sediment, stagnant water)
5.3 Impacts: acidification, H2S toxicity to aquatic organisms and humans, S can corrode infrastructure and equipment
5.4 Sources: industrial emission, mining, atm deposition (SO2 -> SO4 2-), natural (volcanic, decomp of organic matter)

6. P primarily linked to eutrophication in FRESHWATER systems, N for coastal and marine system, S primarily associated with acidification and toxicity RATHER THAN eutrophication

7. P is easier to monitor:
7.1 P has fewer chm forms: orthophosphate (Po4 3-), organic phosphorus (often measured as part of total P); N in many forms (nitrate, nitrite, ammonium, organic nitrogen) each requiring different analytical methods; S can exist as sulphate (SO4 2-), hydrogen sulphide (H2S), and organic S, each with diff behaviour and measurement techniques
7.2 Hehaviour: P tends to bind with soil, relatively stable; N very dynamic and can rapidly transform; S can undergo redox (SO4 2- <-> H2S)
7.3 Analytical methods: P colourimetric methods for orthophosphate, total P -> orthophosphate -> colourimetric assay; N requires seperate methods for each form; S similar to N
7.4 P concentrations are usually higher than N, S
7.5 P comes from mostly point source or area source (soil erosion), but N S could come from atm deposition

8. HOW TO MEASURE??
8.1 P colourimetry
8.2 N colourimetry
8.3 S automated ion chromatography (IC), electrodes for H2S
