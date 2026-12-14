# Project 01 | Residential Parcel Digitization & Parcel Area Analysis

**San Joaquin County, California | ArcGIS Pro**

## Project Overview

This GIS portfolio project demonstrates residential parcel digitization, Assessor's Parcel Number (APN) management, parcel area calculation, geometry quality review, and professional map production.

| Project detail | Description |
| --- | --- |
| Software | ArcGIS Pro |
| Feature count | 69 parcel polygons |
| Coordinate system | NAD 1983 StatePlane California III (US Feet) |
| EPSG | 2227 |
| Data sources | San Joaquin County Parcel Data and World Imagery |
| Area units | Square US Survey Feet |

## Final Map

![Residential parcel digitization final map](images/final-map.png)

## 01. Data Preparation & Digitizing

- Prepared a parcel feature class in a file geodatabase.
- Created and reviewed parcel polygons against the county reference layer and aerial imagery.
- Organized the county reference layer, editable parcel layer, and parcel QC layer.

![Data preparation and digitizing workflow](images/data-preparation.png)

## 02. Attribute Management

- Managed parcel identifiers (APNs) and geometry measurements.
- Added an editable `Area_SqFt` field.
- Used Calculate Geometry Attributes to calculate area in square US Survey Feet for labeling and reporting.
- Example: APN `21029057` has a calculated area of approximately **5,447.49 sq ft**.

![Attribute management and area calculation](images/attribute-management.png)

## 03. Quality Review

- Ran Check Geometry on the parcel QC layer.
- The output table contained no reported geometry issues.
- Reviewed the parcel QC layer and attribute table in ArcGIS Pro.

![Parcel quality review](images/quality-review.png)

## 04. Cartographic Design & Export

- Applied cyan parcel outlines over aerial imagery.
- Displayed APN and parcel area labels.
- Added a legend, north arrow, scale bar, and project details.
- Exported the final layout as a vector PDF with 300 DPI export settings.

![Cartographic design and export](images/cartographic-design.png)

## 05. GIS Project Data & Deliverables

| Deliverable | Included content |
| --- | --- |
| ArcGIS Pro project | `Parcel.aprx` |
| File geodatabase | `SJ_Parcels_Training.gdb` — source, editable and QC parcel layers |
| Shapefile | `Parcel_QC_Shapefile` — 69 QC parcel features and required components |
| Attribute CSV | `Parcel_QC_Attributes.csv` |
| Final map | `Final_ArcGIS_Layout.pdf` |

**[Download GIS Project Data Package (ZIP)](https://github.com/sri4252/GIS-Portfolio-Project-01/blob/main/Project01_Residential_Parcel_Data_Package_FINAL.zip)**

## Technical Skills Demonstrated

- ArcGIS Pro and polygon digitization
- Feature class creation and file geodatabase management
- APN management and attribute editing
- Calculate Geometry Attributes and Check Geometry
- Coordinate system management
- Labeling, symbology and cartographic layout design
- Vector PDF export

## Notes & Limitations

- The Check Geometry result alone does not establish the absence of gaps, overlaps or positional errors and does not replace topology validation.
- Parcel boundaries are not legally authoritative survey boundaries.
- ArcGIS Pro data-source paths may require repair after extraction on another computer.
- County source data should be redistributed only where its source terms permit.

## Project Repository

[View Project on GitHub](https://github.com/sri4252/GIS-Portfolio-Project-01)
