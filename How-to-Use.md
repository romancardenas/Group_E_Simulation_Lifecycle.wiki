
# Launching the application

### &#x1F534;&#x1F534;&#x1F534; ROMAN PLEASE REVIEW THIS SECTION, YOU KNOW BETTER THE DIFFERENCES BETWEEN WINDOWS AND LINUX &#x1F534;&#x1F534;&#x1F534;

The Simulation Lifecycle Management application is a command line application. It can be launched from a bash terminal using the following command on Windows:

`./sim_lifecycle.exe "[workflow path]"`

Where [workflow path] is the path to a workflow JSON file.

# Preparing a workflow JSON file

The following sections describes the content of workflows files that must be provided to the Simulation Lifecycle Management application. Each section of the file will be described subsequently. A complete sample of a workflow file can be found in Appendix 1.

## Output

A workflow file must specify an output folder where all the workflow execution results will be stored. An output folder is specified as follows:

`"output" : "../data/demo_2/output"`

This folder should contain the following, empty sub-folders : 

[[/images/folders.PNG|folder structure image]]

## Data sources

The data sources sections contains all the input geospatial data sources used in the workflow. Each data source must provide a path to an existing and valid GEOJSON file ([https://en.wikipedia.org/wiki/GeoJSON](GEOJSON)). This section should be structured as follows:

```
    "data_sources": [{
            "id": "provinces",
            "path": "../data/demo_2/input/provinces.geojson"
        }, {
            "id": "provinces_vicinities",
            "path": "../data/demo_2/input/provinces_vicinity.geojson"
        }
    ]
```

The **"data_sources"** section is an array where each item represents a single data source. A data source is structured as follows:

- **id**: A string, contains the id used for this data source. This id is referenced in subsequent sections.
- **path**: A string, contains the path to a valid GEOJSON file


## Spatial analysis operations

In a Simulation Lifecycle Management workflow, model parameters are derived from the geospatial data sources through spatial analysis operations. This section contains the information required for the workflow to execute these operations. Workflows currently supports 3 types spatial analysis operations (centroids, select by attributes and closest distance). This section should be structured as follows, individual operations are described below:

```
    "spatial_analysis": [{
            "id": "db_centroids",
            "operation": "centroids",
            "parameters": {
                "data": "provinces"
            }
        }, {
            "id": "db_distance",
            "operation": "closest_distance",
            "parameters": {
                "origin": "db_centroids",
                "destination": "db_centroids"
            }
        }, {
            "id": "hospitals_selected",
            "operation": "select_by_attributes",
            "parameters": {
                "data": "hospitals",
                "field": "odhf_facil",
                "value": "Hospitals"
            }
        }
    ]
```

The **"spatial_analysis"** section is an array where each item represents a spatial analysis operation. Each operation must be structured as follows:

- **id**: A string, contains the id of the operation. Once an operation is executed, its results are added to the data sources of the workflow. Therefore, subsequent operations can use them by providing this id as input data.
- **operation**: A string, contains the name of the operation to execute. Valid values are: centroids, select_by_attributes or closest_distance
- **parameters**: An object, contains the parameters to be used by the operation, see below.

### **Centroids**

The centroids operations extracts the centroids (center of mass) of polygons. It creates and adds a new GEOJSON data source where each geospatial feature is assigned the same properties as its corresponding polygon and a point geometry containing the coordinates of the polygon centroid. Its parameters are structured as follows:

- **data**: A string, contains the id of a data source. This data source must exist in the workflow (either provided as input data or the result of a previous operation) and it must contain Polygon geometry features.

### **Select by attributes**

The select by attributes operation filters features through a simple attribute query. It extracts all features that have a given property equal to a given value. It can be applied to features of any geometry type. Its parameters are structured as follows:

- **data**: A string, contains the id of a data source. This data source must exist in the workflow (either provided as input data or the result of a previous operation).
- **field**: A string, contains the name of the property to evaluate for each feature
- **value**: A string, contains the value of the property to evaluate for each feature

### **Closest Distance**

The closest distance operation determines the closest neighbor between an origin and a destination point geometry data sources. For each feature in the origin data, it will identify the closest neighbor in the destination source through a Euclidean distance calculation.  The result is a GEOJSON data source where each feature has a "from" property and a "to" property that correspond to the id fields of the origin and destination features respectively. Its parameters are structured as follows:

- **origin**: A string, contains the id of the origin data source. This data source must exist in the workflow (either provided as input data or the result of a previous operation) and it must contain Point geometry features.
- **destination**: A string, contains the id of a destination data source. This data source must exist in the workflow (either provided as input data or the result of a previous operation) and it must contain Point geometry features.

## Simulation

### &#x1F534;&#x1F534;&#x1F534; ROMAN I THINK YOU'RE BETTER PLACED TO DO THIS ONE &#x1F534;&#x1F534;&#x1F534;

## Conversion

The conversion section indicates whether the simulation results output by Cadmium should be converted to the DEVS WebViewer format. This section is an object, structured as follows:

```
    "conversion": {
        "fields": "[\"population\",\"susceptible\",\"infected\",\"recovered\"]"
    }
```

This section should haver the following fields:

- fields: A string, contains a JSON template that will be used to properly identify the output variables of the simulation model. Note that the value should be a stringified JSON object. Currently, this template must be a simple Array of strings. Eventually, this could be any object structure.

## Visualization




# Appendix 1: Sample workflow JSON file

```
{
    "data_sources": [{  
            "id": "provinces",  
            "path": "../data/demo_2/input/provinces.geojson"  
        }, {  
            "id": "provinces_vicinities",  
            "path": "../data/demo_2/input/provinces_vicinity.geojson"  
        }  
    ],  
    "spatial_analysis": [{
        "id": "db_centroids",
        "operation": "centroids",
        "parameters": {
            "data": "provinces"
        }
    }, {
        "id": "db_distance",
        "operation": "closest_distance",
        "parameters": {
            "origin": "db_centroids",
            "destination": "db_centroids"
        }
    },{
        "id": "hospitals_selected",
        "operation": "select_by_attributes",
        "parameters": {
            "data": "hospitals",
            "field": "odhf_facil",
            "value": "Hospitals"
        }
    }
    ],
    "simulation": {
        "model_id": "2_2_agent_sir_config",
        "default_config": {
            "cell_type": "sir",
            "delay": "hybrid",
            "state": {
                "population": 100,
                "susceptible": 0.99,
                "infected": 0.01,
                "recovered": 0
            },
            "config": {
                "virulence": 0.4,
                "recovery": 0.6
            }
        },
        "cells": [{
                "source": "provinces",
                "cell_id": "pruid",
                "state": {
                    "population": "PRpop_2016"
                }
            }
        ],
        "vicinities": {
            "source": "provinces_vicinities",
            "from": "from",
            "to": "to",
            "vicinity": {
                "connectivity": "conn",
                "mobility": "mob"
            }
        },
        "config_output_path": "../data/demo_2/scratch/build_simulation_output.json",
        "result_output_path": "../data/demo_2/scratch/run_simulation_output.txt"
    },
    "conversion": {
        "fields": "[\"population\",\"susceptible\",\"infected\",\"recovered\"]",
        "input": "../data/demo_2/scratch/",
        "output": "../data/demo_2/output/"
    },
    "visualization": {
        "output": "../data/demo_2/output/",
        "basemap": "openstreetmap",
		"view":	{
			"center":	[-89, 57],
			"zoom":	5
		},
        "layers": [{
                "id": "provinces",
                "type": "polygon",
                "file": "../data/demo_2/input/provinces.geojson",
                "label": "Provinces",
                "style": "default",
                "model": "pandemic",
                "join": "pruid"
            }
        ],
        "simulation": [{
                "name": "recovered",
                "layer": "provinces",
                "fill": {
                    "type": "quantile",
                    "property": "recovered",
                    "colors": ["rgba(118,42,131,0.85)", "rgba(153,112,171,0.85)", "rgba(194,165,207,0.85)", "rgba(231,212,232,0.85)", "rgba(247,247,247,0.85)", "rgba(217,240,211,0.85)", "rgba(166,219,160,0.85)", "rgba(90,174,97,0.85)", "rgba(27,120,55,0.85)"]
                },
                "stroke": {
                    "type": "static",
                    "width": 1,
                    "color": "rgba(0,0,0,1)"
                }
            },{
                "name": "population",
                "layer": "provinces",
                "fill": {
                    "type": "equivalent",
                    "property": "population",
                    "colors": ["rgba(215,48,39,0.85)", "rgba(244,109,67,0.85)", "rgba(253,174,97,0.85)", "rgba(254,224,144,0.85)", "rgba(255,255,191,0.85)", "rgba(224,243,248,0.85)", "rgba(171,217,233,0.85)", "rgba(116,173,209,0.85)", "rgba(69,117,180,0.85)"]
                },
                "stroke": {
                    "type": "static",
                    "width": 1,
                    "color": "rgba(0,0,0,1)"
                }
            }, {
                "name": "susceptible",
                "layer": "provinces",
                "fill": {
                    "type": "quantile",
                    "property": "susceptible",
                    "colors": ["rgba(247,252,240,0.85)", "rgba(224,243,219,0.85)", "rgba(204,235,197,0.85)", "rgba(168,221,181,0.85)", "rgba(123,204,196,0.85)", "rgba(78,179,211,0.85)", "rgba(43,140,190,0.85)", "rgba(8,104,172,0.85)", "rgba(8,64,129,0.85)"]
                },
                "stroke": {
                    "type": "static",
                    "width": 1,
                    "color": "rgba(0,0,0,1)"
                }
            }, {
                "name": "infected",
                "layer": "provinces",
                "fill": {
                    "type": "quantile",
                    "property": "infected",
                    "colors": ["rgba(140,81,10,0.85)", "rgba(191,129,45,0.85)", "rgba(223,194,125,0.85)", "rgba(246,232,195,0.85)", "rgba(245,245,245,0.85)", "rgba(199,234,229,0.85)", "rgba(128,205,193,0.85)", "rgba(53,151,143,0.85)", "rgba(1,102,94,0.85)"]
                },
                "stroke": {
                    "type": "static",
                    "width": 1,
                    "color": "rgba(0,0,0,1)"
                }
            }
        ]
    }
}
```