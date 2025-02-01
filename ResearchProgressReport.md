

------------------------------------------------ RESEARCH PROGRESS REPORT 1 ------------------------------------------------


        Week: 3
        Commit: 18th Jan 2025
        Aim to upload deliverables by 15th Jan 2025

        "MWNS KNOW YOUR DATA"

Results:

1. Explored the structure of MWNS dataset
    Platform: RStudio IDE
2. Using R, iteratively created png images for each parameter for each river.
    Image: MWNS-CHEMMA/dataExploration/image
    Script: dataExploration/Rscript/MWNSdataExploration.R
    Total number of images: 598
3. Located Monitoring Station through coordinates. See MWNS-CHEMMA/dataExploration/image/GIS/MWNS_mntStation.PNG
    Platform: QGIS

Findings:

1. Inital RStudio IDE setup took some time.
2. It seems there was probably a major, serious pollution event for Big Creek in the late 2019, where several parameters show abrupt concentration increases （i.e. silver, cadnium, nickle, etc)
3. Not all parameters are monitored throughout the duration of the program. Some watershed has very few datapoints (e.g. temperature for Larches Creek)

Next:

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

Results:

1. Produced on jpeg image that shows variation of all parameters of all rivers throughtout the seasonal cycle. See seasonal_trends.png

Findings:

1. KKUT (potassium), NNOTUR (nitrate total), ZIUT (zinc), VVUT (vanadium), TIUT (titanium), CAUT (calcium), CLIDUR (chloride) have higher varaition in summer.
2. River waters were harder as HARDT (hardness) for some rivers
3. Generally, rivers are varying in turbidity during winter-spring phase, i.e. some rivers might be more turbid during winter-spring phase (higher variation in TRUB)


------------------------------------------------ RESEARCH PROGRESS REPORT 2 ------------------------------------------------


        Week: 5
        Commit: 1st Feb 2025
        Aim to upload deliverables by 29th Jan 2025

        "PROBE MWNS DATA"

Reference:

1. Biological Manipulation of Lake Erie and its Ecosystem

![image](https://github.com/user-attachments/assets/8399a2d5-72cd-45fe-be13-49d57ec394bd)

https://storymaps.arcgis.com/stories/94b4c7b8f46e4ad3ab22b7d7da557a02



![Lake Erie eutrophication](https://eoimages.gsfc.nasa.gov/images/imagerecords/77000/77506/erie_tmo_2012081_lrg.jpg)
March 21, 2012
https://www.earthobservatory.nasa.gov/images/77506/lake-erie-stirred-up

Findings:

1. PPUT has the highest amount of samples across the board (all 11 sites).
2. Other parameters have similar amount of samples.