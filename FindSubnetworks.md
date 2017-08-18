## Find Subnetworks

### Summary

Ideally, all stream reaches within a drainage network should be connected between headwaters and
the outflow point of a drainage. The **Find Subnetworks** tool will find disconnected networks 
within a stream network. Each subnetwork is assigned a unique identifier in a new attribute field. 

#### Tool Structure

*Input stream network shapefile*
* A shapefile representing the streamflow in a drainage network.

*Processing output folder*
* Local folder in which the output shapefile will be stored. 
* The tool will export two shapefiles:
  * network_lines.shp
  * network_nodes.shp

*Processing results*
* Text area that will display tool progress and processing results. The results will include
information about the network and subnetworks processed.

*Export to TXT*
* Once tool processing is complete, the user can click this button to export
the tool results as a text file.

[[Images/FindSubnetworksForm.png]]

