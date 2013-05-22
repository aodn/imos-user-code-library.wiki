# 1. Introduction
This document intends to present how to load IMOS NetCDF data into a MATLAB environment, and offers some suggestions about how to use the data once loaded. The starting point is running the NetCDF parser from the IMOS user code library.

The examples provided in this document only represent a tiny bit of the content of most of the NetCDF files. There are usually many more variables available in a NetCDF file, and therefore many other ways to display data.
## 1.1 Installation of the IMOS User Code Library (MATLAB)
The IMOS User Code Library for MATLAB can be downloaded from:
[https://github.com/aodn/imos_user_code_library/tree/master/MATLAB_R2011 ](https://github.com/aodn/imos_user_code_library/tree/master/MATLAB_R2011 )
It can be checked out using a Git client,  or be downloaded as a zip file :
[https://github.com/aodn/imos_user_code_library/archive/master.zip ](https://github.com/aodn/imos_user_code_library/archive/master.zip )
A tertiary toolbox, nctooblox,  needs to be installed. Please follow the description available at [http://code.google.com/p/nctoolbox/](http://code.google.com/p/nctoolbox/).

## 1.2 Finding an IMOS NetCDF File
In order to find a dataset you are interested in, please refer to the portal help:
[http://portalhelp.aodn.org.au/Portal2_help/ ](http://portalhelp.aodn.org.au/Portal2_help/ )A HOWTO has been written to help any user in his way to find an IMOS NetCDF file.

For users who are already familiar with IMOS facilities and datasets, IMOS NetCDF files are also directly accessible via an OPeNDAP catalog at :
[http://thredds.aodn.org.au/thredds/catalog/IMOS/catalog.html ](http://thredds.aodn.org.au/thredds/catalog/IMOS/catalog.html )

Once a NetCDF file has been chosen to work with (See [http://portalhelp.aodn.org.au/Portal2_help/?q=node/112](http://portalhelp.aodn.org.au/Portal2_help/?q=node/112)),  the user needs to go to the 'OPeNDAP Dataset Access Form' page. The 'Data URL' located just above the 'Global Attributes' field is the URL which needs to be replaced in the examples which we'll present in the following sections.

The NetCDF file can also be downloaded to the user’s local machine using the HTTP Server option on the THREDDS options page. In this case, the user has to replace the 'Data URL' variable with the local address of the NetCDF file when using ncParse in the following examples.

# 2. General Features of the IMOS user code library
The first step consists in parsing a NetCDF file, whether this file is available locally or remotely on an OPeNDAP server.


Type in your MATLAB command window:
`		file_URL = 'http://thredds.aodn.org.au/thredds/dodsC/IMOS/eMII/demos/SOOP/SOOP-TMV/VLST_Spirit-of-Tasmania-1/transect/2011/07/IMOS_SOOP-TMV_TSB_20110709T092744Z_VLST_FV02_transect-D2M_END-20110709T203700Z.nc' ;
		dataset = ncParse(file_URL) ;`

## 2.1 Output structure
ncParse provides a Matlab structure with 2 fields variables and metadata. Metadata contains the NetCDF global attributes while variables contains the variable attributes and their values...



## 2.2 Discover Metadata
In order to see all the global attributes available, type in your command window:

`		 metadata: [1x1 struct]
		 variables: [1x1 struct]
		 dimensions: [1x1 struct]`
## 2.3 Discover Variables

## 2.4 Discover Dimensions