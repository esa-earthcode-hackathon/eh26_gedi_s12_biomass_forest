## Project Name
GEDI FOREST Project

## One-line Description
Estimate forest canopy cover profile using GEDI, Sentinel-1/2 and BIOMASS

## Collaborators

| Name                | Role                |
|---------------------|---------------------|
| Participant 1       |  |
| Participant 2       |  |
| Participant 3       |  |


## Study site (bounding box, EPSG4326)
xmin, ymin, xmax, ymax: 11.56, -0.25, 11.66, -0.14

## Planning
Goal is to build a model and train it using Sentinel-1, Sentinel-2 and BIOMASS against the GEDI Lidar data.  Utilise the model to derive a detail forest canopy density map gridded every 5m vertically and every 30m horizontally. The GEDI data will be split into training and validation data.  The reference paper utilised Landsat data only but the team expects that the utilisation of SAR data will enhance the output since the SAR data penetrates the forest canopy.



* Initial idea: "short description"
* Ideation Slide: Add link
* Slack channel: eh26_proj-name
* Final presentation: Add link

## Background

## Goals
Goal is to build a model and train it using Sentinel-1, Sentinel-2 and BIOMASS against the GEDI Lidar data.  Utilise the model to derive a detail forest canopy density map gridded every 5m vertically and every 30m horizontally. The GEDI data will be split into training and validation data.  The reference paper utilised Landsat data only but the team expects that the utilisation of SAR data will enhance the output since the SAR data penetrates the forest canopy.

Stretch goal is to expand the study area.

## Datasets
* Sentinel-1 backscatter - C band SAR, 5.67cm wavelength - little penetration of canopy, interaction with twig and leaf
* Sentinel-2 spectral bands
* BIOMASS ground notched backscatter - S-band SAR - greater penetration of canopy and interaction with larger woody components
* GEDI L2B canopy cover profile

## Workflow/Roadmap
Four ingestion workflows have been developed to ingest and clean the four input datasets. Sentinel-2 and GEDI needing most cleaning - S2 in particular due to cloud cover.

Data was ingested to the defined study area.

After ingestion the data was re-gridded to a common grid in order to make the multi-data datacube. S1 30m grid was chosen as the reference grid.


## Results/Findings

## Lessons Learned

## References

