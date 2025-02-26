***
***

# RESEARCH PROGRESS REPORT 1 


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
***


# RESEARCH PROGRESS REPORT 2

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

1. Created "01-29-Task1.1.R" to find out how many samples per site per parameter. <br>
Script: https://github.com/JoshuaYCai/MWNS-CHEMMA/blob/main/dataExploration/Rscript/01-29-Task1.1.R <br>
Deliverable: 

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

2. Created "01-29-Task1.1.R" to find out how many samples per site per parameter _per season_. <br>
Deliverable: 

![seasonal_sample_counts_AGUT](https://github.com/user-attachments/assets/86b8f9f5-070b-4947-9da9-4924f0846195)
![seasonal_sample_counts_AGUT](https://github.com/user-attachments/assets/a76adc78-fff9-442c-82c8-f39de1b10748)
![seasonal_sample_counts_AGUT](https://github.com/user-attachments/assets/efc9729e-a7b8-4c72-8555-c8c2c23536c1)
![seasonal_sample_counts_BACBOV](https://github.com/user-attachments/assets/3ef0221a-a5f9-409a-b375-30855a316601)
![seasonal_sample_counts_BACGEN](https://github.com/user-attachments/assets/8963ac26-db88-4fea-8b93-0d3a9fbf2506)
![seasonal_sample_counts_BACHUM](https://github.com/user-attachments/assets/614b326e-22e7-4b3f-af21-08bfc58e5158)
![seasonal_sample_counts_BAUT](https://github.com/user-attachments/assets/048268bc-2e54-41ad-a74d-4b21825576a2)
![seasonal_sample_counts_BEUT](https://github.com/user-attachments/assets/db3c838b-db3d-421d-8395-5095475f5c47)
![seasonal_sample_counts_BIUT](https://github.com/user-attachments/assets/c754a522-a541-4557-a66c-7add2928f805)
![seasonal_sample_counts_CAUT](https://github.com/user-attachments/assets/9c83dc46-6031-4acb-9ba7-6e9b39662049)
![seasonal_sample_counts_CDUT](https://github.com/user-attachments/assets/e3820f1c-5572-47dd-af02-7274b6a10eae)
![seasonal_sample_counts_CHLRAC](https://github.com/user-attachments/assets/53637fa1-7cc1-406c-a763-b449f023e845)
![seasonal_sample_counts_CHLRAT](https://github.com/user-attachments/assets/739b1767-afcb-41fe-94f6-f6e78622bced)
![seasonal_sample_counts_CHLRBT](https://github.com/user-attachments/assets/5d0dbe71-24b5-4efa-9894-a3ef4116ac07)
![seasonal_sample_counts_CLIDUR](https://github.com/user-attachments/assets/6c0f5303-0f6d-4868-bc9a-a42a5aa2c37c)
![seasonal_sample_counts_COND25](https://github.com/user-attachments/assets/91a9359f-6b58-419b-9a1b-4c28beb6ef64)
![seasonal_sample_counts_CONDAM](https://github.com/user-attachments/assets/041ec15e-e66e-4f91-88f8-8344b76cfe85)
![seasonal_sample_counts_COUT](https://github.com/user-attachments/assets/6c832c80-c771-4705-8249-6c274e63d63f)
![seasonal_sample_counts_CRUT](https://github.com/user-attachments/assets/b8ae8936-7a24-4b2c-b085-0a58b46a9433)
![seasonal_sample_counts_CUUT](https://github.com/user-attachments/assets/75b08e8c-81a4-49dc-a105-78afebbf4426)
![seasonal_sample_counts_DIC](https://github.com/user-attachments/assets/6122333b-071d-4f42-ad41-8a2fb807dd9c)
![seasonal_sample_counts_DO](https://github.com/user-attachments/assets/698a4c86-619f-43dc-9904-8f01c88c40cf)
![seasonal_sample_counts_DOC](https://github.com/user-attachments/assets/2e63dec6-bee6-4107-b7c7-d9f2a26509a3)
![seasonal_sample_counts_ECMF](https://github.com/user-attachments/assets/42a31398-cdca-4af5-87e6-12704db0fc42)
![seasonal_sample_counts_FEUT](https://github.com/user-attachments/assets/6bee8506-704b-4abd-84fe-01f3dc15f1bc)
![seasonal_sample_counts_FSMF](https://github.com/user-attachments/assets/6dbbe56a-a478-4936-9c60-3fdaa11cacc9)
![seasonal_sample_counts_FWPH](https://github.com/user-attachments/assets/d76b7364-0f26-4cea-8d26-517837721f6b)
![seasonal_sample_counts_FWSTRC](https://github.com/user-attachments/assets/d6456ae0-6984-4934-b76a-34e624a8086d)
![seasonal_sample_counts_FWTEMP](https://github.com/user-attachments/assets/94c3248b-25f8-4519-9f75-68ea420200e9)
![seasonal_sample_counts_HARDT](https://github.com/user-attachments/assets/3e15a3ad-da71-4e6d-b461-7cab55352236)
![seasonal_sample_counts_KKUT](https://github.com/user-attachments/assets/64d6a360-b5ab-440b-8126-0bf81682e1d7)
![seasonal_sample_counts_LIUT](https://github.com/user-attachments/assets/989764b6-139f-4cfe-bede-d62e6f302620)
![seasonal_sample_counts_MGUT](https://github.com/user-attachments/assets/55779bca-03f6-45dc-b979-6451894a2b08)
![seasonal_sample_counts_MNUT](https://github.com/user-attachments/assets/e3d611fc-e1a0-483c-9ac2-0436e343e692)
![seasonal_sample_counts_MOUT](https://github.com/user-attachments/assets/dc1086a8-18c5-4d1d-a30f-6348d21df391)
![seasonal_sample_counts_NAUT](https://github.com/user-attachments/assets/ff0411a1-771c-401f-b5ec-5dac2bb83c4c)
![seasonal_sample_counts_NIUT](https://github.com/user-attachments/assets/2adef50c-8d78-4914-9da4-a7fa68d1e161)
![seasonal_sample_counts_NNHTUR](https://github.com/user-attachments/assets/8c2e2bce-cb16-4517-a02b-15a6d83c307d)
![seasonal_sample_counts_NNO2UR](https://github.com/user-attachments/assets/ad1c089d-fe9d-4ed0-8beb-755b4b555ba6)
![seasonal_sample_counts_NNOTUR](https://github.com/user-attachments/assets/743477aa-d961-48d6-8034-7de480b02d88)
![seasonal_sample_counts_NNTKUR](https://github.com/user-attachments/assets/9d10e408-e33b-4bc3-954c-290b4b734e29)
![seasonal_sample_counts_NO2](https://github.com/user-attachments/assets/e64350ee-a759-43a5-8816-b1c30e9333cd)
![seasonal_sample_counts_NO3](https://github.com/user-attachments/assets/d55ade90-f316-40da-a59e-e2153734fb50)
![seasonal_sample_counts_NTOT](https://github.com/user-attachments/assets/42d5f983-779a-43bb-bd57-b3f4370ca6f5)
![seasonal_sample_counts_PBUT](https://github.com/user-attachments/assets/bde6ad3a-e979-4f80-b22d-be80f798f404)
![seasonal_sample_counts_PH](https://github.com/user-attachments/assets/f4cabde0-b4aa-4523-9f1b-23cecd6634a5)
![seasonal_sample_counts_PO4](https://github.com/user-attachments/assets/b4d72a33-775f-4899-8dda-96109bf313cd)
![seasonal_sample_counts_PPO4FR](https://github.com/user-attachments/assets/ba0f99b3-4d44-4df7-b478-8cfe6afef733)
![seasonal_sample_counts_PPUT](https://github.com/user-attachments/assets/ea970fb7-144b-47cc-ae1a-14ee61c8dab9)
![seasonal_sample_counts_RSP](https://github.com/user-attachments/assets/a42f27cc-43fb-4f94-a6a8-80e67aed961c)
![seasonal_sample_counts_SIO3UR](https://github.com/user-attachments/assets/dea2a4db-471c-4b18-aff5-c3b164f91e0a)
![seasonal_sample_counts_SNUT](https://github.com/user-attachments/assets/f24b586e-4d86-40d3-bc3c-9b0fd204710c)
![seasonal_sample_counts_SRUT](https://github.com/user-attachments/assets/24af4a3b-b9a5-4fdd-9d15-df0d7e3ce636)
![seasonal_sample_counts_SSO4UR](https://github.com/user-attachments/assets/2892fc8f-6cee-40a0-8858-b9288af1d96a)
![seasonal_sample_counts_TDP](https://github.com/user-attachments/assets/66c20285-28b2-40fd-ac6a-cf2a46c0b24e)
![seasonal_sample_counts_TIUT](https://github.com/user-attachments/assets/aeb389c8-341e-432c-879f-4dad52811469)
![seasonal_sample_counts_TP](https://github.com/user-attachments/assets/0f353514-2385-4ba3-96b1-90a252a9c3d9)
![seasonal_sample_counts_TURB](https://github.com/user-attachments/assets/a8c96035-42aa-41de-bd60-55f1277b7575)
![seasonal_sample_counts_TURB_(FNU)](https://github.com/user-attachments/assets/54c3fb73-2c95-4b17-81a1-6c3e4bd18af7)
![seasonal_sample_counts_UUUT](https://github.com/user-attachments/assets/b9a70d58-0685-43af-bb25-f98597e17deb)
![seasonal_sample_counts_VVUT](https://github.com/user-attachments/assets/aefa2ec1-b887-427c-8959-b9c7afd18c54)
![seasonal_sample_counts_ZNUT](https://github.com/user-attachments/assets/362dd4fa-3efc-4db9-ba20-8680f403d54b)
![seasonal_sample_counts_ZRUT](https://github.com/user-attachments/assets/b6033d00-407f-494a-b334-701c970f5431)

3. Created "01-29-Task1.3.R" to summarize all 11 sites chem.csv.  <br>
Deliverable: <br>
[site_parameter_summary.xlsx](https://github.com/user-attachments/files/18669506/site_parameter_summary.xlsx) <br>
[site_summary_priority_parameters.csv](https://github.com/user-attachments/files/18669517/site_summary_priority_parameters.csv)

4. Wrote the initial version of MWNS description for the final paper <br>
https://github.com/JoshuaYCai/MWNS-CHEMMA/wiki/EES1101Y-Research-Paper

5. Found sample counts per site per parameter  
https://github.com/JoshuaYCai/MWNS-CHEMMA/blob/main/sampCountPerSitePerParm.R

### Findings:

1. PPUT has the highest amount of samples across the board (all 11 sites).
2. Other parameters have similar amount of samples.

3. It seems MOECP is very concerned about P concentration for below reasons  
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
5.2 Forms: sulphate (SO4 2-), hydrogen sulphide (H2S) from anaerobic condition (sediment, stagnant water)  
5.3 Impacts: acidification, H2S toxicity to aquatic organisms and humans, S can corrode infrastructure and equipment  
5.4 Sources: industrial emission, mining, atm deposition (SO2 -> SO4 2-), natural (volcanic, decomp of organic matter)  

6. P primarily linked to eutrophication in FRESHWATER systems, N for coastal and marine system, S primarily associated with acidification and toxicity RATHER THAN eutrophication

7. P is easier to monitor  
7.1 P has fewer chm forms: orthophosphate (Po4 3-), organic phosphorus (often measured as part of total P); N in many forms (nitrate, nitrite, ammonium, organic nitrogen) each requiring different analytical methods; S can exist as sulphate (SO4 2-), hydrogen sulphide (H2S), and organic S, each with diff behaviour and measurement techniques  
7.2 Hehaviour: P tends to bind with soil, relatively stable; N very dynamic and can rapidly transform; S can undergo redox (SO4 2- <-> H2S)  
7.3 Analytical methods: P colourimetric methods for orthophosphate, total P -> orthophosphate -> colourimetric assay; N requires seperate methods for each form; S similar to N  
7.4 P concentrations are usually higher than N, S  
7.5 P comes from mostly point source or area source (soil erosion), but N S could come from atm deposition  

8. HOW TO MEASURE??  
8.1 P colourimetry  
8.2 N colourimetry  
8.3 S automated ion chromatography (IC), electrodes for H2S  

        Week 6
        Commit: 2nd Feb 2025
        Update before meeting with advisor

        "MWNS DESCRIPTION"

### Next:

1. Summary stat for each site per parameter  
2. Write essay skeleton  