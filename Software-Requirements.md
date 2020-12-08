1. Users must be able to provide geospatial data as a source for the model generation workflow in the following geospatial data formats: shapefile, CSV, and GeoJSON. The data files provided should also contain non-spatial attributes.

2. Users must be able to select the simulation model to be mapped onto data from a library of models.

3. The system should be portable to any mainstream operating systems: Linux, macOS, and Windows.

4. The system will perform spatial analysis of the geospatial data provided to establish model parameters. The system must support common spatial analysis functions to establish neighbourhood and parameters:
	1. Topological relationships (e.g. intersection, contains, within, and touches);
	2. Geospatial statistics;
	3. Network distance analysis; and
	4. Spatial buffers.

5. Users must be able to provide a workflow file that contains the steps for automated model generation. The system will automatically execute the workflow to convert geospatial data into a Cadmium model configuration file. Through the workflow, the system will:
	1. Map geospatial features onto selected parametric simulation models.
	2. Establish neighbourhoods or couplings through spatial analysis of the geospatial data.
	3. Output a configuration file (json) properly formatted for Cadmium.

6. The system will execute the simulation and return the results.

7. The system must convert the Cadmium results into a common specification for web-based visualization through an existing conversion web service.

8. The system must allow users to configure a simulation visualization (colour, classification of data, number of classes, map symbology, etc.) for the DEVS WebViewer application.