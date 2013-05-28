**Table of Contents**  

- [1. Introduction](https://github.com/aodn/imos_user_code_library/wiki/Using-the-IMOS-User-Code-Library-with-Python#1-introduction)
	- [1.1 Installation of the IMOS User Code Library (1.1 Python)](https://github.com/aodn/imos_user_code_library/wiki/Using-the-IMOS-User-Code-Library-with-Python#11-installation-of-the-imos-user-code-library-11-python)
	- [1.2 Finding an IMOS NetCDF File](https://github.com/aodn/imos_user_code_library/wiki/Using-the-IMOS-User-Code-Library-with-Python#12-finding-an-imos-netcdf-file)
- [2. General Features of the IMOS user code library](https://github.com/aodn/imos_user_code_library/wiki/Using-the-IMOS-User-Code-Library-with-Python#2-general-features-of-the-imos-user-code-library)
	- [2.1 Output structure](https://github.com/aodn/imos_user_code_library/wiki/Using-the-IMOS-User-Code-Library-with-Python#21-output-structure)
	- [2.2 Discover Metadata](https://github.com/aodn/imos_user_code_library/wiki/Using-the-IMOS-User-Code-Library-with-Python#22-discover-metadata)
	- [2.3 Discover Variables](https://github.com/aodn/imos_user_code_library/wiki/Using-the-IMOS-User-Code-Library-with-Python#23-discover-variables)
- [3. Dataset examples – Using the NetCDF Parser for Plotting](https://github.com/aodn/imos_user_code_library/wiki/Using-the-IMOS-User-Code-Library-with-Python#3-dataset-examples-–-using-the-netcdf-parser-for-plotting)
	- [3.1 AATAMS – Animal Tagging and Monitoring -  non QC'd data](https://github.com/aodn/imos_user_code_library/wiki/Using-the-IMOS-User-Code-Library-with-Python#31-aatams-–-animal-tagging-and-monitoring----non-qc'd-data)
	- [3.2 ABOS – Deep Water Mooring](https://github.com/aodn/imos_user_code_library/wiki/Using-the-IMOS-User-Code-Library-with-Python#32-abos-–-deep-water-mooring)
		- [3.2.1 Southern Ocean Time-series -  non QC'd data](https://github.com/aodn/imos_user_code_library/wiki/Using-the-IMOS-User-Code-Library-with-Python#321-southern-ocean-time-series----non-qc'd-data)
	- [3.3 ACORN – Ocean Radar - non QC'd data](https://github.com/aodn/imos_user_code_library/wiki/Using-the-IMOS-User-Code-Library-with-Python#33-acorn-–-ocean-radar---non-qc'd-data)
	- [3.4 ANFOG – Ocean Gliders - QC'd good data](https://github.com/aodn/imos_user_code_library/wiki/Using-the-IMOS-User-Code-Library-with-Python#34-anfog-–-ocean-gliders---qcd-good-data)
	- [3.5 ANMN – National Mooring Network - QC'd good data](https://github.com/aodn/imos_user_code_library/wiki/Using-the-IMOS-User-Code-Library-with-Python#35-anmn-–-national-mooring-network---qcd-good-data)
	- [3.6 AUV – Autonomous Underwater Vehicle - non QC'd data](https://github.com/aodn/imos_user_code_library/wiki/Using-the-IMOS-User-Code-Library-with-Python#36-auv-–-autonomous-underwater-vehicle---non-qc'd-data)
	- [3.7 Argo – Argo Floats Program - non QC'd data](https://github.com/aodn/imos_user_code_library/wiki/Using-the-IMOS-User-Code-Library-with-Python#37-argo-–-argo-floats-program---non-qc'd-data)
	- [3.8 FAIMMS – Wireless Sensor Networks - QC'd good data](https://github.com/aodn/imos_user_code_library/wiki/Using-the-IMOS-User-Code-Library-with-Python#38-faimms-–-wireless-sensor-networks---qcd-good-data)
	- [3.9 SOOP – Ship Of Opportunities](https://github.com/aodn/imos_user_code_library/wiki/Using-the-IMOS-User-Code-Library-with-Python#39-soop-–-ship-of-opportunities)
		- [3.9.1 XBT - expandable bathythermographs - QC'd data](https://github.com/aodn/imos_user_code_library/wiki/Using-the-IMOS-User-Code-Library-with-Python#391-xbt---expandable-bathythermographs---qcd-data)
	- [3.10 SRS – Satellite Remote Sensing](https://github.com/aodn/imos_user_code_library/wiki/Using-the-IMOS-User-Code-Library-with-Python#310-srs-–-satellite-remote-sensing)
		- [3.10.1 Bio-Optical database – Pigment data](https://github.com/aodn/imos_user_code_library/wiki/Using-the-IMOS-User-Code-Library-with-Python#3101-bio-optical-database-–-pigment-data)
		- [3.10.2 Bio-Optical database – Absorption data](https://github.com/aodn/imos_user_code_library/wiki/Using-the-IMOS-User-Code-Library-with-Python#3102-bio-optical-database-–-absorption-data)
		- [3.10.3 GHRSST – L3P mosaic](https://github.com/aodn/imos_user_code_library/wiki/Using-the-IMOS-User-Code-Library-with-Python#3103-ghrsst-–-l3p-mosaic)
		- [3.10.4 GHRSST – L3S – multi swath, multi sensor, one day 3.10.4 – Geographic subset](https://github.com/aodn/imos_user_code_library/wiki/Using-the-IMOS-User-Code-Library-with-Python#3104-ghrsst-–-l3s-–-multi-swath-multi-sensor-one-day-3104-–-geographic-subset)

# 1. Introduction
This document intends to present how to load IMOS NetCDF data into a MATLAB environment, and offers some suggestions about how to use the data once loaded. The starting point is running the NetCDF parser from the IMOS user code library.

The examples provided in this document only represent a tiny bit of the content of most of the NetCDF files. There are usually many more variables available in a NetCDF file, and therefore many other ways to display data.

## 1.1 Installation of the IMOS User Code Library (1.1 Python)

This document intends to present how to load IMOS NetCDF data into a Python environment, and offers some suggestions about how to use the data once loaded. All the examples below will use the NETCDF4 python module (http://code.google.com/p/netcdf4-python/)

The examples provided in this document only represent a tiny bit of the content of most of the NetCDF files. There are usually many more variables available in a NetCDF file, and therefore many other ways to display data.


## 1.2 Finding an IMOS NetCDF File
In order to find a dataset you are interested in, please refer to the portal help:
[http://portalhelp.aodn.org.au/Portal2_help/](http://portalhelp.aodn.org.au/Portal2_help/) . A HOWTO has been written to help any user in his way to find an IMOS NetCDF file.

For users who are already familiar with IMOS facilities and datasets, IMOS NetCDF files are also directly accessible via an OPeNDAP catalog at :
[http://thredds.aodn.org.au/thredds/catalog/IMOS/catalog.html](http://thredds.aodn.org.au/thredds/catalog/IMOS/catalog.html)

Once a NetCDF file has been chosen to work with (See [http://portalhelp.aodn.org.au/Portal2_help/?q=node/112](http://portalhelp.aodn.org.au/Portal2_help/?q=node/112)),  the user needs to go to the 'OPeNDAP Dataset Access Form' page. The 'Data URL' located just above the 'Global Attributes' field is the URL which needs to be replaced in the examples which we'll present in the following sections.

The NetCDF file can also be downloaded to the user’s local machine using the HTTP Server option on the THREDDS options page. In this case, the user has to replace the 'Data URL' variable with the local address of the NetCDF file when using the function 'Dataset' in the following examples.

# 2. General Features of the IMOS user code library
The first step consists of parsing a NetCDF file, whether this file is available locally or remotely on an OPeNDAP server.


Type in your Python command window:
```python
from imosNetCDF import *
from netCDF4  import Dataset

aatams_URL = 'http://thredds.aodn.org.au/thredds/dodsC/IMOS/eMII/demos/AATAMS/marine_mammal_ctd-tag/2009_2011_ct64_Casey_Macquarie/ct64-M746-09/IMOS_AATAMS-SATTAG_TSP_20100205T043000Z_ct64-M746-09_END-20101029T071000Z_FV00.nc'
aatams_DATA = Dataset(aatams_URL)
```

## 2.1 Output structure
Please refer to the netCDF4 module documentation:
['http://netcdf4-python.googlecode.com/svn/trunk/docs/netCDF4-module.html'](http://netcdf4-python.googlecode.com/svn/trunk/docs/netCDF4-module.html
)

## 2.2 Discover Metadata
In order to see all the global attributes available, type in your command window:

```python
metadata = getAttNC(aatams_DATA)
```

```python
 u'abstract': u'CTD Satellite Relay Data Loggers are used to explore how marine mammal behaviour relates to their oceanic environment. Loggers developped at the University of St Andrews Sea Mammal Research Unit transmit data in near real time via the Argo satellite system',
 u'acknowledgment': u'Any users of IMOS data are required to clearly acknowledge the source of the material in the format: "Data was sourced from the Integrated Marine Observing System (IMOS) - IMOS is supported by the Australian Government through the National Collaborative Research Infrastructure Strategy (NCRIS) and the Super Science Initiative (SSI)"',
 u'author': u'Besnard, Laurent',
 u'author_email': u'laurent.besnard@utas.edu.au',
 u'body_code': u'11449',
 u'cdm_data_type': u'Trajectory',
 ...
```

You can attach to the python variable ' title_str ' the corresponding NetCDF metadata attribute:
```python
title_str = metadata['title']
```

```python
u' Temperature, Salinity and Depth profiles in near real time'
```

## 2.3 Discover Variables
In order to list all the variables available in each NetCDF file,  type:
```python
aatams_DATA.variables
```

```python
OrderedDict([(u'TIME', <netCDF4.Variable object at 0x4561bd0>), (u'LATITUDE', <netCDF4.Variable object at 0x4561cd0>), (u'LONGITUDE', <netCDF4.Variable object at 0x4561d50>), (u'TEMP', <netCDF4.Variable object at 0x4561dd0>), (u'PRES', <netCDF4.Variable object at 0x4561e50>), (u'PSAL', <netCDF4.Variable object at 0x4561ed0>), (u'parentIndex', <netCDF4.Variable object at 0x4561f50>), (u'TIME_quality_control', <netCDF4.Variable object at 0x549f050>), (u'LATITUDE_quality_control', <netCDF4.Variable object at 0x549f0d0>), (u'LONGITUDE_quality_control', <netCDF4.Variable object at 0x549f150>), (u'TEMP_quality_control', <netCDF4.Variable object at 0x549f1d0>), (u'PRES_quality_control', <netCDF4.Variable object at 0x549f250>), (u'PSAL_quality_control', <netCDF4.Variable object at 0x549f2d0>)])
```

- To access the Temperature variable :
data values
```python
aatams_DATA.variables['TEMP']
```

- names of corresponding dimension variables
```python
aatams_DATA.variables['TEMP'].dimensions
```

```python
(u'obs',)
```

# 3. Dataset examples – Using the NetCDF Parser for Plotting
## 3.1 AATAMS – Animal Tagging and Monitoring -  non QC'd data

The Australian Animal Tagging And Monitoring System (AATAMS) is a coordinated marine animal tagging project. CTD Satellite Relay Data Loggers are used to explore how marine mammal behaviour relates to their oceanic environment.

NetCDF files can be found at :
[http://thredds.aodn.org.au/thredds/catalog/IMOS/AATAMS/marine_mammal_ctd-tag/catalog.html](http://thredds.aodn.org.au/thredds/catalog/IMOS/AATAMS/marine_mammal_ctd-tag/catalog.html)

In the example below, we demonstrate how to use the netCDF4 module to plot all the animal's dives as a single profile time-series of temperature, measured by a CTD tag.

To paste the code in your Python environment, please copy it from :
[https://github.com/aodn/imos_user_code_library/blob/master/Python/demos/aatams.py](https://github.com/aodn/imos_user_code_library/blob/master/Python/demos/aatams.py)
![Illustration](https://github.com/aodn/imos_user_code_library/raw/master/Python/demos/aatams1.jpg)
_Example of a Temperature Profile Time-series from AATAMS data_

![Illustration](https://github.com/aodn/imos_user_code_library/raw/master/Python/demos/aatams2.jpg)
Example of a Temperature profile from AATAMS data

##  3.2 ABOS – Deep Water Mooring
### 3.2.1 Southern Ocean Time-series -  non QC'd data
The Southern Ocean Time Series (SOTS) sub-facility provides high temporal resolution observations in sub-Antarctic waters. Observations are broad and include measurements of physical, chemical and biogeochemical parameters from multiple deep-water moorings.

NetCDF files can be found at :
[http://thredds.aodn.org.au/thredds/catalog/IMOS/ABOS/SOTS/catalog.html](http://thredds.aodn.org.au/thredds/catalog/IMOS/ABOS/SOTS/catalog.html)

In the example below, the netCDF4 module is used to extract temperature data from a Pulse mooring instrument and then produce a temperature time series plot.

To paste the code in your Python environment, please copy it from :
[https://github.com/aodn/imos_user_code_library/blob/master/Python/demos/abos.py](https://github.com/aodn/imos_user_code_library/blob/master/Python/demos/abos.py)
![Illustration](https://github.com/aodn/imos_user_code_library/raw/master/Python/demos/abos.jpg)

## 3.3 ACORN – Ocean Radar - non QC'd data
The Australian Coastal Ocean Radar Network (ACORN) facility comprises a coordinated network of HF radars delivering real-time, non-quality controlled and delayed-mode, quality controlled surface current data into a national archive.


NetCDF files can be found at :
[http://thredds.aodn.org.au/thredds/catalog/IMOS/ACORN/catalog.html](http://thredds.aodn.org.au/thredds/catalog/IMOS/ACORN/catalog.html)

Monthly aggregated files are also available in the following folders:
monthly_gridded_1h-avg-current-map_QC
monthly_gridded_1h-avg-current-map_non-QC

In the example below, we demonstrate how to use the netCDF4 module to plot  velocity data for one time value only in a latitude / longitude grid.

To paste the code in your Python environment, please copy it from :
[https://github.com/aodn/imos_user_code_library/blob/master/Python/demos/acorn.py](https://github.com/aodn/imos_user_code_library/blob/master/Python/demos/acorn.py)

![Illustration](https://github.com/aodn/imos_user_code_library/raw/master/Python/demos/acorn.jpg)
_Example of a Sea Water Speed gridded data with a Velocity Field from ACORN data_

## 3.4 ANFOG – Ocean Gliders - QC'd good data
The Australian National Facility for Ocean Gliders (ANFOG), with IMOS/NCRIS funding, deploys a fleet of eight gliders around Australia.

NetCDF files can be found at :
[http://thredds.aodn.org.au/thredds/catalog/IMOS/ANFOG/seaglider/catalog.html](http://thredds.aodn.org.au/thredds/catalog/IMOS/ANFOG/seaglider/catalog.html)

In the example below, we demonstrate how to use the netCDF4 module to plot  salinity data as well as depth data in a same graph. Only the data points with a Quality Control flag greater than 1 (which means 'good data' , please refers to IMOS NetCDF User Manual for a description of the Quality Control, available at [http://imos.org.au/facility_manuals.html](http://imos.org.au/facility_manuals.html))

To paste the code in your Python environment, please copy it from :
[https://github.com/aodn/imos_user_code_library/blob/master/Python/demos/anfog.py](https://github.com/aodn/imos_user_code_library/blob/master/Python/demos/anfog.py)
![Illustration](https://github.com/aodn/imos_user_code_library/raw/master/Python/demos/anfog.jpg)
_Example of Sea Water Time-series taken during a SeaGlider Dive. Filtered to plot good data only_


## 3.5 ANMN – National Mooring Network - QC'd good data
The Australian National Mooring Network Facility is a series of national reference stations and regional moorings designed to monitor particular oceanographic phenomena in Australian coastal ocean waters.


NetCDF files can be found at :
[http://thredds.aodn.org.au/thredds/catalog/IMOS/ANMN/catalog.html](http://thredds.aodn.org.au/thredds/catalog/IMOS/ANMN/catalog.html)

In the example below, we demonstrate how to use the netCDF4 module to plot the U current variable measured with an ADCP instrument (in Western Australia).

To paste the code in your Python environment, please copy it from :
[https://github.com/aodn/imos_user_code_library/blob/master/Python/demos/anmn_adcp.py](https://github.com/aodn/imos_user_code_library/blob/master/Python/demos/anmn_adcp.py)

![Illustration](https://github.com/aodn/imos_user_code_library/raw/master/Python/demos/anmn_adcp.jpg)
_Example of a Sea Water Velocity plot from ADCP data_

## 3.6 AUV – Autonomous Underwater Vehicle - non QC'd data
The IMOS Autonomous Underwater Vehicle (AUV) Facility operates an ocean going AUV called Sirius capable of undertaking high resolution, geo-referenced survey work.

NetCDF files can be found at :
[http://thredds.aodn.org.au/thredds/catalog/IMOS/AUV/catalog.html](http://thredds.aodn.org.au/thredds/catalog/IMOS/AUV/catalog.html)

In the example below, the netCDF4 module is used to extract depth, temperature, and time data and then produce a multiple time-series plot showing the variation of water temperature with depth and time during the robot’s dive. 

To paste the code in your Python environment, please copy it from :
[https://github.com/aodn/imos_user_code_library/blob/master/Python/demos/auv.py](https://github.com/aodn/imos_user_code_library/blob/master/Python/demos/auv.py)

![Illustration](https://github.com/aodn/imos_user_code_library/raw/master/Python/demos/auv.jpg)
_Example of a Temperature Time-series plot during an AUV dive_

## 3.7 Argo – Argo Floats Program - non QC'd data
Argo floats have revolutionised our understanding of the broad scale structure of the oceans to 2000 m depth. In the past 10 years more high resolution hydrographic profiles have been provided by Argo floats then from the rest of the observing system put together. Each Argo float is identified by a unique identification number called a WMO ID.


NetCDF files can be found at : 
[http://thredds.aodn.org.au/thredds/catalog/IMOS/Argo/aggregated_datasets/catalog.html](http://thredds.aodn.org.au/thredds/catalog/IMOS/Argo/aggregated_datasets/catalog.html)

In the examples below, we demonstrate how to use the netCDF4 module to plot Argo data from an aggregated file ( One file per year per basin : Atlantic, Indian, Pacific North, Pacific South). 


To paste the code in your Python environment, please copy it from :
[https://github.com/aodn/imos_user_code_library/blob/master/Python/demos/Argo.py](https://github.com/aodn/imos_user_code_library/blob/master/Python/demos/Argo.py)

![Illustration](https://github.com/aodn/imos_user_code_library/raw/master/Python/demos/Argo2.jpg)
_Example of a Sea Water Temperature profile from an Argo float_


![Illustration](https://github.com/aodn/imos_user_code_library/raw/master/Python/demos/Argo1jpg)
_Example of a Sea Water Temperature Time-series profile from an Argo float with its location over time_

## 3.8 FAIMMS – Wireless Sensor Networks - QC'd good data
The IMOS Facility for Intelligent Monitoring of Marine Systems is a sensor network established in the Great Barrier Reef off the coast of Queensland, Australia. A 'sensor network' is an array of small, wirelessly interconnected sensors that collectively stream sensor data to a central data aggregation point. Sensor networks can be used to provide spatially dense bio-physical measurements in real-time. 

NetCDF files can be found at : 
[http://thredds.aodn.org.au/thredds/catalog/IMOS/FAIMMS/catalog.html](http://thredds.aodn.org.au/thredds/catalog/IMOS/FAIMMS/catalog.html)

In the example below, we demonstrate how to use the netCDF4 module to plot a temperature time-series. Only data points which have a flag value equal to 1 are used (which means 'good data', please refers to IMOS NetCDF User Manual for a description of the Quality Control, available at [http://imos.org.au/facility_manuals.html](http://imos.org.au/facility_manuals.html)).

To paste the code in your Python environment, please copy it from :
[https://github.com/aodn/imos_user_code_library/blob/master/Python/demos/faimms.py](https://github.com/aodn/imos_user_code_library/blob/master/Python/demos/faimms.py)

![Illustration](https://github.com/aodn/imos_user_code_library/raw/master/Python/demos/faimms.jpg)
_Example of a Sea Water Temperature at 5m depth on the Great Barrier Reaf from FAIMMS data_

## 3.9 SOOP – Ship Of Opportunities
### 3.9.1 XBT - expandable bathythermographs - QC'd data
IMOS Ship of Opportunity Underway Expandable Bathythermographs (XBT) group is a research and data collection project working within the IMOS Ship of Opportunity Multi-Disciplinary Underway Network sub-facility. 

NetCDF files can be found at :
[http://thredds.aodn.org.au/thredds/catalog/IMOS/SOOP/SOOP-XBT/catalog.html](http://thredds.aodn.org.au/thredds/catalog/IMOS/SOOP/SOOP-XBT/catalog.html)

In the example below, we demonstrate how to use the netCDF4 module to plot a XBT temperature profile. 

To paste the code in your Python environment, please copy it from :
[https://github.com/aodn/imos_user_code_library/blob/master/Python/demos/soop_xbt.py](https://github.com/aodn/imos_user_code_library/blob/master/Python/demos/soop_xbt.py)
![Illustration](https://github.com/aodn/imos_user_code_library/raw/master/Python/demos/soop_xbt2.jpg)
_Example of Sea Water Temperature Profile from XBT data_
![Illustration](https://github.com/aodn/imos_user_code_library/raw/master/Python/demos/soop_xbt1.jpg)
_Example of Sea Water Temperature Time-series Profile from XBT data with the profiles location_


## 3.10 SRS – Satellite Remote Sensing 
### 3.10.1 Bio-Optical database – Pigment data 
The bio-optical data base underpins the assessment of ocean colour products in the Australian region (e.g. chlorophyll a concentrations, phytoplankton species composition and primary production). 

NetCDF files can be found at : 
[http://thredds.aodn.org.au/thredds/catalog/IMOS/SRS/BioOptical/catalog.html](http://thredds.aodn.org.au/thredds/catalog/IMOS/SRS/BioOptical/catalog.html)

In the example below, we demonstrate how to use the netCDF4 module to plot a Chlorophyll-a  profile (High Performance Liquid Chromatography of pigments in discrete sea-water samples)

To paste the code in your Python environment, please copy it from :
[https://github.com/aodn/imos_user_code_library/blob/master/Python/demos/srs_BioOptical_pigment.py](https://github.com/aodn/imos_user_code_library/blob/master/Python/demos/srs_BioOptical_pigment.py)

![Illustration](https://github.com/aodn/imos_user_code_library/raw/master/Python/demos/srs_BioOptical_pigment.jpg)
_Example of Pigment Data Profile from the BioOptical database dataset_

### 3.10.2 Bio-Optical database – Absorption data 
The bio-optical data base underpins the assessment of ocean colour products in the Australian region (e.g. chlorophyll a concentrations, phytoplankton species composition and primary production). 

NetCDF files can be found at : 
[http://thredds.aodn.org.au/thredds/catalog/IMOS/SRS/BioOptical/catalog.html](http://thredds.aodn.org.au/thredds/catalog/IMOS/SRS/BioOptical/catalog.html)

In the example below, we demonstrate how to use the netCDF4 module to plot (1) the variation of Absorption coefficients of CDOM (gilvin) in discrete sea-water samples at different wavelengths and (2) the variation of absorption coefficients of CDOM at different wavelengths and different depths. 

To paste the code in your Python environment, please copy it from :
[https://github.com/aodn/imos_user_code_library/blob/master/Python/demos/srs_BioOptical_absorption.py](https://github.com/aodn/imos_user_code_library/blob/master/Python/demos/srs_BioOptical_absorption.py)


![Illustration](https://github.com/aodn/imos_user_code_library/raw/master/Python/demos/srs_BioOptical_absorption1.jpg)
_Example of Absorption Data plot from the BioOptical database dataset_
![Illustration](https://github.com/aodn/imos_user_code_library/raw/master/Python/demos/srs_BioOptical_absorption2.jpg)
_Example of Absorption Data at different depth from the BioOptical database dataset_

### 3.10.3 GHRSST – L3P mosaic
Please refer to the SRS product Help page : [http://portalhelp.aodn.org.au/Portal2_help/?q=node/149](http://portalhelp.aodn.org.au/Portal2_help/?q=node/149)

NetCDF files can be found at : 
[http://thredds.aodn.org.au/thredds/dodsC/IMOS/SRS/GHRSST-SSTsubskin/](http://thredds.aodn.org.au/thredds/dodsC/IMOS/SRS/GHRSST-SSTsubskin/)

In the example below, we demonstrate how to use the netCDF4 module to plot the Sea Surface Temperature from a gridded data product.

**Warning** : this dataset can take a while to be loaded on your machine.
To paste the code in your Python environment, please copy it from :
[https://github.com/aodn/imos_user_code_library/blob/master/Python/demos/srs_l3p.py](https://github.com/aodn/imos_user_code_library/blob/master/Python/demos/srs_l3p.py)
![Illustration](https://github.com/aodn/imos_user_code_library/raw/master/Python/demos/srs_l3p.jpg)
_Example of Sea Surface Temperature plot from a L3P product centered on the GBR_


### 3.10.4 GHRSST – L3S – multi swath, multi sensor, one day 3.10.4 – Geographic subset
Please refer to the SRS product Help page : http://portalhelp.aodn.org.au/Portal2_help/?q=node/149

NetCDF files can be found at : 
[http://thredds.aodn.org.au/thredds/dodsC/IMOS/SRS/SRS-SST/L3S-01day/](http://thredds.aodn.org.au/thredds/dodsC/IMOS/SRS/SRS-SST/L3S-01day/)

In the example below, we demonstrate how to use the netCDF4 module to plot the Sea Surface Temperature from a gridded data product

**Warning** : this dataset can take a while to be loaded on your machine.
To paste the code in your Python environment, please copy it from :
[https://github.com/aodn/imos_user_code_library/blob/master/Python/demos/srs_l3s.py](https://github.com/aodn/imos_user_code_library/blob/master/Python/demos/srs_l3s.py)
![Illustration](https://github.com/aodn/imos_user_code_library/raw/master/Python/demos/srs_l3s.jpg)
_Example of Sea Surface Temperature plot from a L3S product_
