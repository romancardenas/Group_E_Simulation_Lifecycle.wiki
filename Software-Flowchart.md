First of all, the user must first describe the simulation workflow that he/she wants to execute. The function read_workflow reads a JSON file that contains the necessary all this information and returns a WorkFlow structure with the desired parameters. Before any further step, the software asserts that the provided workflow is valid by calling the validate_workflow function. For example, if the user wants to perform a simulation, but he/she doesn't specify any input data, the application will terminate prematurely. 

If the provided workflow is valid, the software will inspect it to check if the user wants to perform any spatial analysis, simulate a scenario, or create visualization files for the DEVS WebViewer. 

When a spatial analysis is required, the application calls the read_geospatial_data to load the original input data from a GeoJSON file. Then, the software performs any spatial analysis selected by the user (e.g., spatial operations, spatial buffers, spatial relationships, or finding the closest features between two different feature sets). 

If the user specified in the workflow that he/she wanted to make a Cell-DEVS simulation with Cadmium, the application creates all the needed simulation configuration files by calling the select_model and build_scenario functions. Then, it performs the simulation with the run_simulation function. 

Finally, when the user defines in the workflow that he/she wants to process the simulation output data to view the results using the DEVS WebViewer application, the application will convert the simulation logs and create a visualization file according to the visualization options specified in the workflow. 


![Simulation_Lifecycle_ Flowchart](https://user-images.githubusercontent.com/71035708/101849534-d945ef80-3b25-11eb-9203-6e11df8a1328.jpg)