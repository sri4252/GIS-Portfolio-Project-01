# GIS & AutoCAD Project Portfolio

**Sri Vydehi Marni** | ArcGIS Pro | AutoCAD 2026

[GitHub Profile](https://github.com/sri4252)

Parcel mapping / Urban infrastructure / CAD–GIS conversion / Utility drafting

## Project index

1. [Residential Parcel Digitization & Parcel Area Analysis](https://github.com/sri4252/GIS-Portfolio-Project-01)

2. [San Francisco Urban Infrastructure Mapping](https://github.com/sri4252/San-Francisco-Urban-Infrastructure-GIS)

3. [Electrical Utility CAD–GIS Data Conversion](https://github.com/sri4252/CAD-GIS-Electrical-Utility-Data-Conversion)

4. [Electrical Utility Infrastructure Drafting & Asset Management](https://github.com/sri4252/Electrical-Utility-Infrastructure-Drafting_Project)

---

## Project 01 — Residential Parcel Digitization & Parcel Area Analysis

[View project on GitHub](https://github.com/sri4252/GIS-Portfolio-Project-01)

San Joaquin County, California | ArcGIS Pro

**PROJECT**

Residential parcel digitizing, APN management, parcel area calculation, and map

production.

**SOFTWARE**

ArcGIS Pro

**FEATURES**

69 parcel polygons in the project workflow.

**COORDINATE SYSTEM**

NAD 1983 StatePlane California III (US Feet), EPSG:2227.

### Final map layout

![Final map layout](portfolio_images/page-04.png)

### 01 | DATA PREPARATION & DIGITIZING

A parcel feature class was prepared for editing in a file geodatabase. Parcel polygons were created and reviewed

against the county reference layer and aerial imagery.

Parcel polygon features being created in the editable parcel layer.

Wider subdivision view showing parcel boundaries against aerial imagery.

Data organization: The project includes a county parcel reference layer, an editable parcel layer, and a parcel QC

layer.

![Portfolio workflow evidence — PDF page 5](portfolio_images/page-05.png)

### 02 | ATTRIBUTE MANAGEMENT

The parcel attribute table stores parcel identifiers and geometry measurements. An editable Area_SqFt field was

added and calculated in square US Survey Feet for map labeling and area reporting.

Attribute table visible during editing; APN and geometry fields are shown.

Calculate Geometry Attributes tool configured to calculate area in Square US Survey Feet.

Example attribute: APN 21029057 has a calculated area of approximately 5,447.49 square feet in the project data.

![Portfolio workflow evidence — PDF page 6](portfolio_images/page-06.png)

### 03 | QUALITY REVIEW

A Check Geometry operation was run on the parcel QC layer. The output table displayed no reported rows. This is a

basic geometry review and does not replace topology validation or legal boundary verification.

Parcel_Geometry_Check output table with no reported geometry issues.

Parcel QC layer and attribute table displayed in ArcGIS Pro.

![Portfolio workflow evidence — PDF page 7](portfolio_images/page-07.png)

### 04 | CARTOGRAPHIC DESIGN & EXPORT

The final map uses cyan parcel outlines, APN and area labels, aerial imagery, a legend, north arrow, scale bar, and

project details. The layout was exported as a vector PDF.

ArcGIS Pro layout editing with the north arrow selected.

Vector PDF export settings showing 300 DPI vector resolution.

Skills demonstrated: ArcGIS Pro, polygon digitizing, feature class creation, geodatabase management, attribute

editing, Calculate Geometry Attributes, Check Geometry, labeling, symbology, layout design, and PDF export.

Quality-review note: The Check Geometry output contained no reported rows. This result alone does not establish that there are no

gaps, overlaps, or positional errors. Parcel boundaries should not be represented as legally authoritative survey boundaries.

![Portfolio workflow evidence — PDF page 8](portfolio_images/page-08.png)

### 05 | GIS PROJECT DATA & DELIVERABLES

The project data package is provided separately so reviewers can inspect the GIS data in addition to the

finished map and workflow evidence.

Deliverable

Included content

ArcGIS Pro project

Parcel.aprx — project document; data sources may need to be repaired after extraction.

File geodatabase

SJ_Parcels_Training.gdb — source parcel layer, editable parcel layer, and QC parcel layer.

Shapefile

Parcel_QC_Shapefile — 69 QC parcel features with required shapefile components.

Attribute CSV

Parcel_QC_Attributes.csv — parcel attribute values for review.

Final map

Final_ArcGIS_Layout.pdf — exported map layout.

Coordinate system: NAD 1983 StatePlane California III, US Survey Feet (EPSG:2227).

Feature count: 69 features in the QC parcel layer.

Download: Project01_Residential_Parcel_Data_Package.zip is supplied as a separate companion file with this

portfolio.

The geodatabase also contains the county parcel source layer. Share source data only where its source terms permit redistribution.

The included ArcGIS Pro project may require data-source repair when opened on another computer.

---

## Project 02 — San Francisco Urban Infrastructure Mapping

[View project on GitHub](https://github.com/sri4252/San-Francisco-Urban-Infrastructure-GIS)

Geospatial data digitization, attribute management and cartographic visualization

**OBJECTIVE**

Build a multi-layer map of selected urban infrastructure in San Francisco.

**GEOMETRY**

Point facilities, line transportation features and polygon park areas.

**SPATIAL REFERENCE**

NAD 1983 StatePlane California III (US Feet) | EPSG:2227.

**OUTPUT**

A thematic infrastructure map with legend, scale, north arrow and metadata.

Scope: selected features, not a comprehensive or authoritative city inventory.

### Final map layout

![Final map layout](portfolio_images/page-12.png)

### Transportation digitization

Line feature creation and classification using aerial imagery.

01  |  Local road geometry and editing workflow

02  |  Selected road feature and classification attributes

![Portfolio workflow evidence — PDF page 13](portfolio_images/page-13.png)

### Parks and recreation

Polygon digitization and descriptive attributes.

01  |  Park polygons across the study area

02  |  Selected Presidio polygon and attribute information

![Portfolio workflow evidence — PDF page 14](portfolio_images/page-14.png)

### Public safety facilities

Point feature mapping for emergency services.

01  |  Fire station locations and attribute table

02  |  Police station location mapping

![Portfolio workflow evidence — PDF page 15](portfolio_images/page-15.png)

### Health and education

Point mapping and tabular information for community facilities.

01  |  Hospital features and attribute table

02  |  School records and mapped locations

![Portfolio workflow evidence — PDF page 16](portfolio_images/page-16.png)

### Financial facilities and integration

Bank mapping and combined infrastructure visualization.

01  |  Bank features and attribute records

02  |  Combined point infrastructure layers

![Portfolio workflow evidence — PDF page 17](portfolio_images/page-17.png)

### Cartographic design

Coordinate reference and final layout preparation.

01  |  Projected coordinate system in ArcGIS Pro

02  |  Final map layout with cartographic elements

![Portfolio workflow evidence — PDF page 18](portfolio_images/page-18.png)

### Deliverables and limitations

Portfolio documentation and interpretation of the mapped features.

**DELIVERED**

Original exported infrastructure map and selected workflow screenshots.

**DATA SOURCES**

Satellite imagery (Vantor credit visible), manual digitization and compiled locations.

**DATA QUALITY**

Feature locations and digitized boundaries are approximate; completeness is not verified.

**ATTRIBUTE PROVENANCE**

Any illustrative or simulated values should not be treated as verified facility statistics.

**PROJECT DATA**

Editable geodatabase and project package are not included in this PDF.

Access complete GIS data package on GitHub

---

## Project 03 — Electrical Utility CAD–GIS Data Conversion

[View project on GitHub](https://github.com/sri4252/CAD-GIS-Electrical-Utility-Data-Conversion)

Bidirectional DWG to Shapefile and Shapefile to DWG conversion using a simulated electrical distribution network.

Figure 1. Original CAD drawing displayed in ArcGIS Pro.

Scope: poles, transformers, overhead and underground conductors, service connections, roads and building footprints. Local

training coordinates; not actual utility infrastructure.

![Portfolio workflow evidence — PDF page 21](portfolio_images/page-21.png)

### DWG to GIS feature extraction

Imported the original DWG into ArcGIS Pro, identified CAD geometry layers and selected Data > Export Features to create

GIS feature classes.

Figure 2. Export Features command selected on a CAD feature layer.

The workflow separates point, polyline and polygon geometry for downstream GIS use.

![Portfolio workflow evidence — PDF page 22](portfolio_images/page-22.png)

### Geodatabase and map output

Created feature classes in the project file geodatabase and displayed the exported geometry independently of the original

DWG layer.

Figure 3. Exported feature classes visible in the Catalog and map.

Annotation and CAD styling may require separate handling when converting formats.

![Portfolio workflow evidence — PDF page 23](portfolio_images/page-23.png)

### Map documentation

Prepared a PDF map export in ArcGIS Pro to document the simulated electrical distribution layout.

Figure 4. Export Map pane configured for PDF output.

The screenshot documents export configuration, not proof of a completed PDF map export.

![Portfolio workflow evidence — PDF page 24](portfolio_images/page-24.png)

### Shapefile geometry validation

Checked the delivered shapefile headers and DBF record counts. An initial polygon export contained polyline geometry; the

corrected PolygonZ dataset resolves that issue.

Figure 5. Corrected polygon shapefile components visible in Windows File Explorer.

Verified records: Electrical_Points — 66 (PointZ); Electrical_Lines — 212 (PolylineZ); Electrical_Polygons_Corrected — 99

(PolygonZ). Counts include drawing elements, not necessarily unique utility assets.

![Portfolio workflow evidence — PDF page 25](portfolio_images/page-25.png)

### Shapefile to DWG conversion

Used Export To CAD with Electrical_Points, Electrical_Lines and Electrical_Polygons_Corrected. Output format:

DWG_R2018.

Figure 6. Successful Export To CAD execution, with output Electrical_Converted.dwg.

Outcome: Both original and converted DWG files are present in the delivered archive. Internal CAD geometry, attribute

preservation and network connectivity were not independently validated.

Skills: CAD–GIS interoperability, geoprocessing, geometry QA/QC, utility mapping and spatial data management.

![Portfolio workflow evidence — PDF page 26](portfolio_images/page-26.png)

---

## Project 04 — Electrical Utility Infrastructure Drafting & Asset Management

[View project on GitHub](https://github.com/sri4252/Electrical-Utility-Infrastructure-Drafting_Project)

AutoCAD 2026  |  2D Drafting  |  Electrical Distribution Network

Pole & transformer mapping  /  Conductor editing  /  Underground cable drafting

Prepared by: Sri Vydehi Marni

Simulated training project

### 01 | Layer management

Reviewed the 11 drawing layers, including poles, transformers, overhead conductors, underground cables, service connections and

roads.

![Portfolio workflow evidence — PDF page 28](portfolio_images/page-28.png)

### 02 | Pole attribute editing

Used the Enhanced Attribute Editor to enter Steel in the MATERIAL field for pole P037.

![Portfolio workflow evidence — PDF page 29](portfolio_images/page-29.png)

### 03 | New pole placement

Used COPY and object snapping to position a new pole between existing assets.

![Portfolio workflow evidence — PDF page 30](portfolio_images/page-30.png)

### 04 | Conductor segmentation

Used BREAKATPOINT to split the overhead conductor at P051. The selected segment is shown between P034 and P051.

![Portfolio workflow evidence — PDF page 31](portfolio_images/page-31.png)

### 05 | Dimensioning

Documented a 50-foot span between P034 and P051 using aligned dimensioning.

![Portfolio workflow evidence — PDF page 32](portfolio_images/page-32.png)

### 06 | Transformer placement

Copied an existing transformer block to a new position near P051.

![Portfolio workflow evidence — PDF page 33](portfolio_images/page-33.png)

### 07 | Transformer attributes

Entered asset ID T011 in the Enhanced Attribute Editor. The block includes voltage, circuit, status, material and rating fields.

![Portfolio workflow evidence — PDF page 34](portfolio_images/page-34.png)

### 08 | Underground cable drafting

Worked with the magenta underground cable layer and the new transformer connection. This is a simulated drafting exercise, not a

validated engineering design.

![Portfolio workflow evidence — PDF page 35](portfolio_images/page-35.png)
