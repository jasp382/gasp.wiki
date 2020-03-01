GeoData Algorithms for Spatial Problems (GASP)
====================

The GeoData Algorithms for Spatial Problems (GASP) is a free and open source library for geospatial data science.
It consistes of a set of Python Methods to support the automatization of spatial data science activities based on Geographic Information Systems Software inside any application. These Python Methods could be included in any high-level application for spatial analysis.

How to:
====================

- GASP dependencies installation:

	- [Ubuntu/Debian;](install/install_debian.md)
	- [CentOS7;](install/install_centos7.md)
	- MS Windows (docs under development).

- [GASP package installation;](install/gasp_main.md)

- [GASP tools description:]

	- [GIS Tools translated to Python;](components/gis_tools_md)
	- [Spatial Data Science methods, algorithms or procedures;](components/spatial_data_science.md)
	- ... (more components are currently under development)

Use GASP without installation
====================

It is possible to use GASP Python package without any configuration. For that, just download the virtual machine vm_gasp using the following URL: https://vgi.uc.pt/vgi/vm/vm_gasp/

The only requirement is to have 7Zip and VirtualBox 6.x installed. The first to decompress the vm_gasp.7z and the second to run the virtual machine (vm_gasp.vbox).

The access to the virtual machine is performed with the following credentials:

<b>User: </b>gisuser
<br>
<b>Password: </b>gisuser

To test GASP tools, just activate the virtual python environment with the name gaspenv, as shown in the following example:

	workon gaspenv

Also to test GASP, anyone can use the data available in the /home/gisuser/gasp_data_sample folder.

Bug reports
====================
<b>If a bug is found or if there is any problem during GASP setup, please send an email to the administrator of this repository (jpatriarca@mat.uc.pt).</b>

License information
====================

See the file \"LICENSE\" for information about the terms & conditions and a DISCLAIMER OF ALL WARRANTIES.

