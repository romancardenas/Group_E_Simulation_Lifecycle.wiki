
# Launching the application

The Simulation Lifecycle Management application is a command-line application. It can be launched from a bash terminal using the following command on Windows:

`./sim_lifecycle.exe "[workflow path]"`

Where [workflow path] is the path to a workflow JSON file.

# Preparing a workflow JSON file

The following sections describe the content of workflows files that must be provided to the Simulation Lifecycle Management application. Each section of the file will be described subsequently. A complete sample of a workflow file can be found in Appendix 1.

## Output

A workflow file must specify an output folder where all the workflow execution results will be stored. An output folder is specified as follows:

```
"output" : "OUTPUT_DIR"
```

where **`OUTPUT_DIR`** is a string that describes a path to a folder that will contain the outcome of the application.

## Data sources

The data sources section contains all the input geospatial data sources used in the workflow. Each data source must provide a path to an existing and valid [GEOJSON file](https://en.wikipedia.org/wiki/GeoJSON). This section should be structured as follows:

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

The **`"data_sources"`** section is an array where each item represents a single data source. A data source is structured as follows:

- **`id`**: A string, contains the ID used for this data source. This ID is referenced in subsequent sections.
- **`path`**: A string, contains the path to a valid GEOJSON file. This path must be relative to the `bin` directory of the simulation workflow application.

## Spatial analysis operations

In a Simulation Lifecycle Management workflow, model parameters are derived from the geospatial data sources through spatial analysis operations. This section contains the information required for the workflow to execute these operations. Workflows currently support 3 types of spatial analysis operations: centroids, select by attributes, and closest distance. This section should be structured as follows, individual operations are described below:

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

The **`"spatial_analysis"`** section is an array where each item represents a spatial analysis operation. Each operation must be structured as follows:

- **`id`**: A string, contains the ID of the operation. Once an operation is executed, its results are added to the data sources of the workflow as a new data source with this ID. Therefore, subsequent operations can use them by providing this ID as input data.
- **`operation`**: A string, contains the name of the operation to execute. Valid values are: `centroids`, `select_by_attributes`, or `closest_distance`
- **`parameters`**: A JSON object, contains the parameters to be used by the operation, see below.

### **Centroids**

The centroids operations extract the centroids (center of mass) of polygons. It creates and adds a new GeoJSON data source where each geospatial feature is assigned the same properties as its corresponding polygon and a point geometry containing the coordinates of the polygon centroid. Its parameters are structured as follows:

- **`data`**: A string, contains the ID of a data source. This data source must exist in the workflow (either provided as input data or the result of a previous operation) and it must contain Polygon geometry features.

### **Select by attributes**

The select by attributes operation filters features through a simple attribute query. It extracts all features that have a given property equal to a given value. It can be applied to features of any geometry type. Its parameters are structured as follows:

- **data**: A string, contains the id of a data source. This data source must exist in the workflow (either provided as input data or the result of a previous operation).
- **field**: A string, contains the name of the property to evaluate for each feature
- **value**: A string, contains the value of the property to evaluate for each feature

### **Closest Distance**

The closest distance operation determines the closest neighbor between an origin and a destination point geometry data sources. For each feature in the origin data, it will identify the closest neighbor in the destination source through a Euclidean distance calculation.  The result is a GeoJSON data source where each feature has a `"from"` property and a `"to"` property that correspond to the ID fields of the origin and destination features respectively. Its parameters are structured as follows:

- **`origin`**: A string, contains the ID of the original data source. This data source must exist in the workflow (either provided as input data or the result of a previous operation) and it must contain Point geometry features.
- **`destination`**: A string, contains the ID of a destination data source. This data source must exist in the workflow (either provided as input data or the result of a previous operation) and it must contain Point geometry features.

## Simulation

The simulation section indicates what simulation scenario is going to be executed by Cadmium Cell-DEVS. This section is an object, structured as follows:

```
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
                "source": "db_ottawa",
                "cell_id": "dbuid",
                "state": {
                    "population": "id"
                }
            }
        ],
        "vicinities": {
            "source": "vicinities_ottawa",
            "from": "from",
            "to": "to",
            "vicinity": {
                "connectivity": "conn",
                "mobility": "mob"
            }
        }
    }
```

This section should have the following fields:

- **`model_id`**: ID of the Cadmium Cell-DEVS model to be used in the simulation. This ID must coincide with the name of an executable in the Cadmium Cell-DEVS models library. So far, we only support those models of the [Cadmium Cell-DEVS tutorial](https://github.com/SimulationEverywhere-Models/Cadmium-CellDEVS-Tutorial):
    - `2_1_agent_sir`: Simple Susceptible-Infective-Recovered model. 
    - `2_2_agent_sir_config`: Susceptible-Infective-Recovered model. Virulence and recovery rates can be modified using configuration parameters.
    - `2_3_agent_sird`: Susceptible-Infective-Recovered-Deceased model. Virulence, recovery, and fatality rates can be modified using configuration parameters.
    - `2_4_agent_sirds`: Susceptible-Infective-Recovered-Deceased-Recovered model. Virulence, recovery, fatality, and immunity rates can be modified using configuration parameters.
- **`default_config`**: This JSON object specifies the default configuration of every cell in the simulation. You must specify the following parameters:
    - `cell_type`: ID of the cell model that Cadmium must use for this cell. It depends on the selected model. So far, the models of the library only use one cell type each:
        - `2_1_agent_sir`: set `cell_type` to `sir`.
        - `2_2_agent_sir_config`: set `cell_type` to `sir`.
        - `2_3_agent_sird`: set `cell_type` to `sird`.
        - `2_4_agent_sirds`: set `cell_type` to `sirds`.
    - `delay`: Cell delay buffer. It must be `transport`, `hybrid`, or `inertial`.
    - `state`: default state for every cell in the scenario. It depends on the selected model. For instance, if a Cell-DEVS model uses simply a number, then the value of `state` must be a number. On the other hand, if a cell state is represented using a complex structure, the value of `state` must be an object. For the available models, you must use the following parameters:
         - `2_1_agent_sir`: `{"population": DEFAULT_POPULATION, "susceptible": DEFAULT_SUSCEPTIBLE, "infected": DEFAULT_INFECTED, "recovered": DEFAULT_RECOVERED}`
        - `2_2_agent_sir_config`: `{"population": DEFAULT_POPULATION, "susceptible": DEFAULT_SUSCEPTIBLE, "infected": DEFAULT_INFECTED, "recovered": DEFAULT_RECOVERED}`
        - `2_3_agent_sird`: `{"population": DEFAULT_POPULATION, "susceptible": DEFAULT_SUSCEPTIBLE, "infected": DEFAULT_INFECTED, "recovered": DEFAULT_RECOVERED, "deceased": DEFAULT_DECEASED}`
        - `2_4_agent_sirds`: `{"population": DEFAULT_POPULATION, "susceptible": DEFAULT_SUSCEPTIBLE, "infected": DEFAULT_INFECTED, "recovered": DEFAULT_RECOVERED, "deceased": DEFAULT_DECEASED}`
    - `config` (optional): default configuration for every cell in the scenario. It depends on the selected model. For instance, very simple models do not need `config` field, as they don't use configuration parameters. For the available models, you must use the following parameters:
        - `2_1_agent_sir`: Not used.
        - `2_2_agent_sir_config`: `{"virulence": DEFAULT_VIRULENCE, "recovery": DEFAULT_RECOVERY}`
        - `2_3_agent_sird`: `{"virulence": DEFAULT_VIRULENCE, "recovery": DEFAULT_RECOVERY, "fatality": DEFAULT_FATALITY}`
        - `2_4_agent_sirds`: `{"virulence": DEFAULT_VIRULENCE, "recovery": DEFAULT_RECOVERY, "fatality": DEFAULT_FATALITY, "immunity": DEFAULT_IMMUNITY}`
- **`cells`**: This field is an array of objects that map data sources with cells of the desired simulation. Each of these objects must contain the following parameters:
    - `source`: ID of the data source that contains cells information.
    - `cell_id`: data source feature label name that contains the ID of each cell. Usually, the feature with the cell ID is `"dbuid"`.
    - `cell_type` (optional): data source feature label name that contains the cell type of each cell. You only need to add this field if you want to override the default cell type. Current supported Cell-DEVS models do not have cell type heterogeneity. Therefore, it is still not needed.
    - `delay` (optional): data source feature label name that contains the delay buffer ID of each cell. You only need to add this field if you want to override the default delay buffer. The value of this feature must be either `"transport"`, `"hybrid"`, or `"inertial"`.
    - `state` (optional): data source feature label name that contains the initial state of each cell. You only need to add this field if you want to override the default state. If the cell state is a complex structure represented by a JSON object, users must select a different feature for each state field to be overwritten. For example, if the user only wants to overwrite the population of a cell in a SIR model, he/she must describe it as follows: `"state": {"population": "FEATURE_LABEL_CONTAINING_CELL_POPULATION"}`. The rest of the state fields are inherited from the default cell state.
    - `config`(optional): data source feature label name that contains the configuration of each cell. You only need to add this field if you want to override the default configuration. If the cell configuration is a complex structure represented by a JSON object, users must select a different feature for each state field to be overwritten. For example, if the user only wants to overwrite the virulence of the pandemic on a cell in a SIR model, he/she must describe it as follows: `"config": {"virulence": "FEATURE_LABEL_CONTAINING_PANDEMIC_VIRULENCE"}`. The rest of the configuration fields are inherited from the default cell state.
- **`vicinities`**: Object that maps one of the data sources with the vicinities between cells (i.e., neighborhood). The `vicinities` object must contain the following parameters:
    - `source`: ID of the data source that contains cells' vicinities information.
    - `from`: data source feature label name that contains the ID of the source cell (i.e., the neighboring cell).
    - `to`: data source feature label name that contains the ID of the destination cell (i.e., the influenced cell).
    - `vicinity`: data source feature label name that contains the vicinity between the cells. If the vicinity is a complex structure represented by a JSON object, users must select a different feature for *EVERY* state field: in contrast with the state or the configuration of cells, there are no default parameters for vicinities, so these must be completely described in the data source. The simulation models that are currently supported have the same complex structure for the vicinity between cells. In your workflow file, it will look like `"vicinity": {"connectivity": "FEATURE_LABEL_CONTAINING_CONNECTIVITY", "mobility": "FEATURE_LABEL_CONTAINING_MOBILITY"}`

**NOTE**: every cell in the simulation scenario must have at least one neighboring cell.

**NOTE**: remember to add each cell to its own neighborhood if applies.

**NOTE**: the software does not allow more than one vicinity between two exact cells.

## Conversion

The conversion section indicates whether the simulation results output by Cadmium should be converted to the DEVS WebViewer format. This section is an object, structured as follows:

```
    "conversion": {
        "fields": "[\"population\",\"susceptible\",\"infected\",\"recovered\"]"
    }
```

This section should have the following fields:

- **`fields`**: A string, contains a JSON template that will be used to properly identify the output variables of the simulation model. Note that the value should be a stringified JSON object. Currently, this template must be a simple Array of strings. Eventually, this could be any object structure.

## Visualization

The visualization section provides all the necessary information to construct a visualization package for the GIS DEVS WebViewer. The [GIS DEVS WebViewer](https://staubibr.github.io/arslab-web/app-gis-v2/index.html) is an OpenLayers based GIS Web Mapping application that can be used to visualize DEVS results. This section is an object that should be constructed as follows:

```
    "visualization": {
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
                    "colors": ["rgba(215,48,39,0.85)", "rgba(244,109,67,0.85)", ..., "rgba(116,173,209,0.85)", "rgba(69,117,180,0.85)"]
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
                    "colors": ["rgba(247,252,240,0.85)", "rgba(224,243,219,0.85)", ..., "rgba(8,104,172,0.85)", "rgba(8,64,129,0.85)"]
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
                    "colors": ["rgba(140,81,10,0.85)", "rgba(191,129,45,0.85)", ..., "rgba(53,151,143,0.85)", "rgba(1,102,94,0.85)"]
                },
                "stroke": {
                    "type": "static",
                    "width": 1,
                    "color": "rgba(0,0,0,1)"
                }
            }
        ]
    }
```

This section should have the following fields:

- **`basemap`**: A string, identifies the basemap to be used by the map. Only `"openstreetmap"` is supported at the moment.
- **`view`**: An object, identifies the initial extent to be shown on the map. This object is structured as follows:
   - **`center`**: An array of floats, contains 2 numbers, the first one representing the initial longitude and the second, the initial latitude
   - **`zoom`**: An integer, contains the initial zoom level for the map.
- **`layers`**: An array of objects, contains layer objects that will be used to create geospatial feature layers to be added to the map. Each layer is structured as follows:
   - **`id`**: A string, contains the id for this layer, the id is used to link geospatial feature layers to simulation variables
   - **`type`**: A string, contains the layer geometry type. This can be either point, line, polygon
   - **`file`**: A string, contains the path to the GeoJSON file with the features to show on the layer 
   - **`label`**: A string, contains a label that will be associated with the layer in the GUI (_Currently unused_)
   - **`stylep`**: A string, contains a style id that identifies the default style to use for this layer. This id must correspond to a style present in the styles section described below. (_Currently unused_)
   - **`model`**: A string, contains a label that will be used to identify the simulation model employed. (_Currently unused_)
   - **`join`**: A string, contains the join field that will be used to link simulation results with geospatial features
- **`simulation`**: An array of objects, contains simulation variables to be linked with geospatial features and shown on the map. Each item is structured as follows:
   - **`name`**: A string, the name of the simulation variable to show, used for labeling purposes
   - **`layer`**: A string, the id of the geospatial feature layer to be associated with this simulation variable, this id must correspond to one of the layers defined previously.
   - **`fill`**: An object, contains the parameters required to show a fill style on geospatial features according to the simulation data. This style specification is only applicable to geospatial layers with 'polygon' or 'point' geometry.  This field is optional. If not specified, the application will use a default, static style. The structure of this object is variable. It is explained below.
   - **`stroke`**: An object, contains the parameters required to show a stroke style on geospatial features according to the simulation data. This field is optional. If not specified, the application will use a default, static style. The structure of this object is variable. It is explained below.
   - **`radius`**: An object, contains the parameters required to show a radius style on geospatial features according to the simulation data. This style specification is only applicable to geospatial layers with 'point' geometry. This field is optional. If not specified, the application will use a default, static style. The structure of this object is variable. It is explained below. 

## Specifying styles

A style is an object used to render a geometry feature. The application currently supports either static based or variable based rendering and style variations can be applied to fill colors and point radius, depending on the type of geometry shown. Features rendered with a static style will always show the same style, regardless of the state of the model it is associated with. Features rendered with a variable based style will show a style that depends on the state of its corresponding simulation model. In this case, the distribution of values is classified into either quantiles or equivalent classes and each feature is assigned a style according to which class its state belongs. In future work, more symbol methodologies will be added to the Viewer and therefore, supported by the Simulation Lifecycle Management Application.

### Fill style

A fill style applies to either 'point' or 'polygon' geometry features. A fill style is structured as follows:

```
   "fill": {
      "type": "quantile",
      "property": "recovered",
      "color": "rgba(118,42,131,0.85)",
      "colors": ["rgba(118,42,131,0.85)", "rgba(153,112,171,0.85)", ..., "rgba(90,174,97,0.85)", "rgba(27,120,55,0.85)"]
   }
```

This section should have the following fields:

- **`type`**: A string, indicates which type of style to use. `"static"` will result in a static style, as described above. `"quantile"` will result in a variable style based on a quantile classification. `"equivalent"` will result in a variable style based on an equivalent classification.
- **`property`**: A string, indicates the property from the simulation model state to use for rendering. This property should correspond to one of the fields in the template string specified in the conversion section.
- **`color`**: A string, indicates the red, green, blue, and alpha values to color the feature. This field is only used for static typestyles.
- **`colors`**: An array of strings, indicates the colors to associate with each class of the variable style. The number of style classes is determined by the number of colors in this array. This field is only used for variable typestyles.

### Stroke style

A stroke style applies to any type of geometry features. Currently, only static stroke styles are supported. A stroke style is structured as follows:

```
   "stroke": {
      "type": "static",
      "width": 1,
      "color": "rgba(0,0,0,1)"
   }
```

This section should have the following fields:

- **`type`**: A string, indicates which type of style to use. "static" will result in a static style, as described above.  
- **`width`**: An integer, indicates the width of the stroke for the feature.
- **`color`**: A string, indicates the red, green, blue, and alpha values to color the stroke of the feature. This field is only used for static typestyles.

### Radius style

A radius style applies only to 'point' geometry features. A radius style is structured as follows:

```
   "radius": {
      "type": "quantile",
      "property": "New Infective",
      "min" : 4,
      "max" : 25,
      "classes" : 9
   }
```

This section should have the following fields:

- **`type`**: A string, indicates which type of style to use. "static" will result in a static style, as described above. "quantile" will result in a variable style based on a quantile classification. "equivalent" will result in a variable style based on an equivalent classification.
- **`property`**: A string, indicates the property from the simulation model state to use for rendering. This property should correspond to one of the fields in the template string specified in the conversion section.
- **`min`**: An integer, indicates the size of the radius used for the first classification bucket
- **`max`**: An integer, indicates the size of the radius used for the last classification bucket
- **`classes`**: An integer, indicates the number of classes used for the classification. Radius sizes for each classification bucket will be determined using the minimum and maximum radii specified above.

# Visualizing the results

1. Once the Simulation Lifecycle Management Application has finished processing the workflow, the visualization output will be available in the visualization subfolder contained in the output folder that was specified. The number of files in this folder may vary since the number of GeoJSON files depends on the number of layers present in the **layers** section of the workflow file. Here is an example of what you may see:

[[/images/viz_output.PNG|visualization output]]

2. Go to the [GIS DEVS WebViewer application](https://staubibr.github.io/arslab-web/app-gis-v2/index.html), you should see the following interface:

[[/images/Viz_GUI.PNG|visualization GUI]]

3. Drag and drop the files from the `output/visualization` folder onto the dashed box of the GIS DEVS WebViewer application. You should see a map appear that shows the geospatial feature layers, as configured in the **`visualization`** section of the workflow file. At this point, you can use this application to navigate through the simulation results, animate the map, record a video, etc.

[[/images/Viz_Final.PNG|Data loaded]]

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