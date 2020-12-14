# Group E - A solution for simulation lifecycle management

This wiki is the main source of documentation for the users and developers of the software. Please read the [README file](https://github.com/romancardenas/Group_E_Simulation_Lifecycle/blob/main/README.md) which provides a brief description of the application and the instructions to build, test and execute the application.

## Table of Contents
* [Project Description](#project-description)
* [Software Requirements](#software-requirements)
* [Software Design](#software-design)
* [Documentation](#documentation)

## Project Description
In many domains of application, Modeling and Simulation (M&S) has shown to be useful to study real-world systems and to support decision-making through models that abstract the systems under study. M&S requires fewer resources and involves less risk than studying the system itself. It is a way to evaluate new or upgraded systems without compromising limited resources, interrupting operations, compromising safety, etc. However, building accurate models that adequately represent real-world systems is a difficult and time-consuming task that requires extensive domain knowledge and a deep understanding of the simulation method used. Because of the significant effort involved in understanding a specific domain and building the required models, the tendency in the field is to build single-use simulators.

Generic simulation methods, such as the Discrete Event System Specification (DEVS), are well-positioned to break down the disciplinary silos. DEVS supports hierarchical and modular model development, it favors reusability for models. It is based on a rigorous formalism to manage inputs and outputs of atomic models, the basic block of the specification. Atomic models can be integrated into larger, more complex coupled models. Regardless, because of its lack of approachability, the DEVS specification sees only limited usage in the industry and outside the research community. Compounding the issue is the fact that DEVS approachability rarely is the subject of research by the community. Thus, the available development environment, particularly for non-expert users, does not adequately support modeling, experiment management, or building DEVS based applications.

Over the past decade of conferences in the field of modeling and simulation, panels of eminent researchers have identified several grand challenges that should guide research by the community. Notably, two of these challenges are related to the approachability of the discipline by non-expert users:

1. Fujimoto identifies the need to lessen the burden on the modelers by reducing the efforts required to develop models [1]. It should be possible to compose existing models of subsystems into an accurate model of a wider system.
2. Taylor et al. identify the democratization of M&S as a challenge to be addressed [2]. Researchers now require adequate tools that will support them in building online platforms, mobile applications, developing customized robot behaviors, planning the use of space, etc. These tools empower researchers in fields other than M&S to collaborate across multiple application domains.

In this project, we propose to implement a workflow-based approach for complete simulation lifecycle management. Through this system, users will be able to submit geospatial data, convert them into spatial DEVS simulation models, and execute the simulation using the Cadmium simulator developed at the Advanced Real-Time Simulation Laboratory. Simulation results will then be optimized for web visualization in the DEVS WebViewer developed in the same laboratory.

### References
[1] R. M. Fujimoto, "Research challenges in parallel and distributed simulation," ACM Transactions on Modeling and Computer Simulation (TOMACS), vol. 26, no. 4, p. 29, 2016. 

[2] S. J. Taylor, A. Khan, L. K. Morse, A. Tolk, L. Yilmaz, J. Zander, and P. J. Mosterman, "Grand challenges for modeling and simulation: simulation everywhere — from cyberinfrastructure to clouds to citizens," Simulation: Transactions of the Society for Modeling and Simulation International, vol. 91, no. 7, pp. 648-665, 2015.

## Software Requirements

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

## Software Design

First of all, the user must first describe the simulation workflow that he/she wants to execute. The function read_workflow reads a JSON file that contains the necessary all this information and returns a WorkFlow structure with the desired parameters. Before any further step, the software asserts that the provided workflow is valid by calling the validate_workflow function. For example, if the user wants to perform a simulation, but he/she doesn't specify any input data, the application will terminate prematurely. 

If the provided workflow is valid, the software will inspect it to check if the user wants to perform any spatial analysis, simulate a scenario, or create visualization files for the DEVS WebViewer. 

When a spatial analysis is required, the application calls the read_geospatial_data to load the original input data from a GeoJSON file. Then, the software performs any spatial analysis selected by the user (e.g., spatial operations, spatial buffers, spatial relationships, or finding the closest features between two different feature sets). 

If the user specified in the workflow that he/she wanted to make a Cell-DEVS simulation with Cadmium, the application creates all the needed simulation configuration files by calling the select_model and build_scenario functions. Then, it performs the simulation with the run_simulation function. 

Finally, when the user defines in the workflow that he/she wants to process the simulation output data to view the results using the DEVS WebViewer application, the application will convert the simulation logs and create a visualization file according to the visualization options specified in the workflow. 


![Simulation_Lifecycle_ Flowchart](https://user-images.githubusercontent.com/71035708/101849534-d945ef80-3b25-11eb-9203-6e11df8a1328.jpg)

##  Documentation

* [Developer Documentation](https://github.com/romancardenas/Group_E_Simulation_Lifecycle/wiki/4.-Developer-Documentation)

* [User Documentation](https://github.com/romancardenas/Group_E_Simulation_Lifecycle/wiki/3.-User-Documentation:-How-to-Use)