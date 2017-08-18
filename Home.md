## What is GNAT?
The **Geomorphic Network and Analysis Toolbox (GNAT)** is a set of tools designed to process 
geospatial stream network datasets and generate geomorphic attributes and metrics. GNAT can 
work with stream network data from almost any source, however it works best with USGS National 
Hydrologic Dataset ([NHD](https://nhd.usgs.gov)) networks, or data derived from NHD.

## What is GNAT for?
GNAT was originally developed to support the geomorphic attribute analysis and modeling efforts 
of the Integrated Status and Effectiveness Monitoring Program ([ISEMP](http://isemp.org)) and 
Columbia Habitat Monitoring Program ([CHaMP](https://www.champmonitoring.org)). However, the 
tools found within GNAT are flexible enough to be used in a wide variety of data processing and
 analysis efforts involving geospatial stream network data. 

## How does GNAT work?
GNAT is built with Python, and designed as a plugin for [QGIS](http://www.qgis.org), a free and
 open source desktop GIS software application. Many processes used in GNAT are based on 
 [graph theory](https://en.wikipedia.org/wiki/Graph_theory), and its tools rely heavily on the 
 excellent [NetworkX](https://networkx.readthedocs.io/en/stable/) library.

## What can GNAT do?
* Stream network data processing
* Geomorphic metric generation
* Segmention
* Delineation of catchment areas

## [Download and Installation](https://github.com/SouthForkResearch/pyGNAT/wiki/Releases)

GNAT is developed and maintained by [Jesse Langdon](#) for [South For Research, Inc.](http://www.southforkresearch.org)