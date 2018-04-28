# Architecture V1 4/14/18

![Pipeline.jpg](https://github.com/DS420-Cobras/DS420-Cobras/blob/master/Images/Pipeline.jpg)

# Architecture V2 4/21/18

![PipelineV2.JPG](https://github.com/DS420-Cobras/DS420-Cobras/blob/master/Images/PipelineV2.png)

The green path is pretty straightforward.  Download & read csv files form the KDD site, create a Panda dataframe, create a KDD-compliant submission file, and submit. As of 4/21/18, most of this is working except for the submission file creation part.

The black path represents multiple simultaneous data explorations, such as geospatial visualization (Exp1) or Azure TDSP IDEAR (Exp2).  Once we find one method that works, we'll "promote it" to the green path.