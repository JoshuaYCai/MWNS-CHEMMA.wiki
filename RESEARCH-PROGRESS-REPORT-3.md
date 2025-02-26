***
***

# RESEARCH PROGRESS REPORT 3 


        Week: 9
        Commit: 25th Feb 2025
        Note: untimely, sick for a week from 19th Feb (norovirus)..

        "OUTLIER HANDLING & CHEMMA APPLICABILITY"

### Results:


1. Using R, iteratively created png images for Priority List parameter for each river.  
Script: https://github.com/JoshuaYCai/MWNS-CHEMMA/blob/main/02-05-Task1.3.R

![boxplot_ALKT](https://github.com/user-attachments/assets/81615849-7a4b-43e7-8eee-089a341b8f52)
![boxplot_CAUT](https://github.com/user-attachments/assets/ddb77949-ec33-45c7-9890-5df3e7140728)
![boxplot_SSO4UR](https://github.com/user-attachments/assets/1974058b-8ab1-4bbf-9bd1-508bc119e53d)
![boxplot_CLIDUR](https://github.com/user-attachments/assets/6ba0c114-d9cf-4509-994c-a8178f8a8075)
![boxplot_CUUT](https://github.com/user-attachments/assets/c4adcfeb-a562-4ba7-b4a2-118d8f87d27b)
![boxplot_FEUT](https://github.com/user-attachments/assets/6b604dc5-8e59-4b5f-8b9d-48d632343eb9)
![boxplot_KKUT](https://github.com/user-attachments/assets/c9adbc1c-bde6-465a-9da2-14f306e108f1)
![boxplot_MGUT](https://github.com/user-attachments/assets/a232aa4b-81a1-4547-9517-68f4e9f84358)
![boxplot_MNUT](https://github.com/user-attachments/assets/f3539794-3452-4ca6-9fdd-fc37d2c614b3)
![boxplot_NAUT](https://github.com/user-attachments/assets/319e9363-e567-4d85-88a7-a4a9c69cf53d)
![boxplot_SIO3UR](https://github.com/user-attachments/assets/f3071897-2f3b-4451-aad5-b09efd9f77c2)
![boxplot_SSO4UR](https://github.com/user-attachments/assets/1204dc6a-6965-4b67-ac9e-5455d27fd9f3)

I have yet decided to get the granularity down to 1 site, 1 season, 1 parameter, after consulting with my Advisor, because it seems there is usually only one outlier per site per parameter.

2. Confirmed that red crosses represent outliers, which is datapoint outside of 1.5-IQR. And isolated mild outliers and extreme outliers  
Script: https://github.com/JoshuaYCai/MWNS-CHEMMA/blob/main/02-05-Task1.2.R

site - max_value  

> 1 big creek - 478  
> 2 gage creek - 8.78  
> 3 garvey creek - 96  
> 4 larches creek - 56.2  
> 5 little ausable - 34.2  
> 6 nanticoke creek - 265  
> 7 nissouri creek - 278  
> 8 north creek - 82.7  
> 9 north maitland - 49.8  
> 10 smith creek - 275  
> 11 venison creek - 242  
  
  
3. Summarized A-List parameters in table format

![image](https://github.com/user-attachments/assets/dc3fb1b8-d182-4606-a4fb-84f954e25671)



4. Drafted description on how MWNS data can be easily used in CHEMMA  
URL: https://1drv.ms/w/c/e8ed5be3304f47dc/EWDbQoMTAZlCrNQnIUJzWb8BbEp6O-LSfZFfnsvgmLyNvg?e=YDuq6F

### Findings:

1. Understanding 1.5 IQR took some time, especially difference between Upper Whisker Limit and Max Observed Value. Undergrad stat not enough..
2. It seems extreme outliers exist for several parameters --> further investigation
3. temp.csv, turb.csv might be of use later?

### Next:

1. Find out how to deal with outliers within Priority List parameters
2. Find out Priority List seasonal trends / Long-term trends?







