
# Turtle Dove Spatial Patterns: Habitats and Migrations

## Project Overview

This project investigates the spring migration patterns, stopover behaviour and habitat use of the European turtle dove (*Streptopelia turtur*) using GNSS tracking data and geospatial analysis.

The project was conducted as part of my Bachelor's thesis in Wildlife Management Engineering at the Hungarian University of Agriculture and Life Sciences (MATE) in 2025.

Six turtle doves were tracked from Cyprus during the spring migration of 2023 to improve our understanding of their migration ecology and contribute to future conservation strategies.

## Objectives

- Identify spring migration routes originating from Cyprus.
- Identify and delineate potential stopover sites.
- Investigate the spatial and temporal behaviour of tracked individuals.
- Assess habitat use through land cover analysis.

## Tools and Technologies

- **QGIS 3.36.1** – Geospatial processing, analysis and visualisation.
- **GPS/GNSS telemetry** – Wildlife tracking and movement data.
- **CORINE Land Cover 2018** – Habitat and land cover classification.
- **DBSCAN** – Density-based spatial clustering.
- **Minimum Convex Polygons (MCP)** – Spatial delineation of stopover areas.

## Spatial Methodology

The geospatial workflow consisted of the following stages:

1. Preparation and processing of GNSS tracking data.
2. Reconstruction and visualisation of individual migration routes.
3. Identification of spatial clusters using DBSCAN.
4. Delineation of stopover areas using Minimum Convex Polygons.
5. Spatial overlay of stopover areas with CORINE Land Cover 2018.
6. Calculation of weighted land cover composition and assessment of habitat use.

## Key Findings

- All six tracked individuals reached the southern coast of Turkey.
- Four individuals reached central Anatolia.
- Two individuals were successfully tracked as far as Ukraine.
- Central Anatolia emerged as an important stopover region among the tracked individuals.
- Habitat analysis indicated substantial use of agricultural mosaics and relatively limited use of urbanised and heavily forested areas.


## Visualisations

### Fieldwork and Data Collection

GNSS transmitter deployment on European turtle doves.

![Fieldwork](figures/fieldwork.png)

### Spring Migration Routes

Spatial representation of the spring migration routes of the six tracked individuals originating from Cyprus.

![Migration Routes](figures/migration_routes.png)

### Spatial Clustering

Application of DBSCAN to identify spatial clusters of GNSS observations.

![DBSCAN Clustering](figures/dbscan_clustering.png)

### Stopover Site Identification

Identification and spatial delineation of stopover sites in central Anatolia.

![Stopover Sites](figures/stopover_sites.png)

### Habitat Analysis

Spatial overlay of delineated stopover areas with CORINE Land Cover 2018.

![Habitat Overlay](figures/habitat_overlay.png)

### Weighted Habitat Composition

Weighted land cover composition across the analysed stopover areas.

![Habitat Use](figures/habitat_use.png)


## Limitations

The study was limited by its relatively small sample size, differences in transmitter performance and gaps in GNSS observations. The eventual fate of the tracked individuals could not be confirmed following the loss of transmitter signals.

## Project Documents

- [Full Bachelor's Thesis](documents/Turtle%20Dove%20Spatial%20Patterns%20Habitats%20and%20Migration-Final-combined.pdf)
- [Thesis Summary](documents/Turtle%20Dove%20Spatial%20Thesis%20summary.pdf)
- [Thesis Defence Presentation](documents/Turtle-Dove-Spatial-Patterns-Habitats-and-Migration.pdf)

## Author

**Vasilis Hadjiyerou**

BSc Wildlife Management Engineering

Hungarian University of Agriculture and Life Sciences (MATE)

2025

**Thesis Supervisor:** Dr. Gergely Tibor Schally
