# Purpose and goals

This application is intended to serve as a multi-model, data-agnostic, multi-platform hydrologic cycle modelling tool for hydrologists with some computer skills. While it is optimized to interact with an [alerta5DBIO](https://github.com/jbianchi81/alerta5DBIO) instance as the main data storage (for observations and simulations/forecasts), its agnostic design allows the use of simple csv, json or yaml files. In the future, additional data source types are planned to be added, such as WaterML 2.0 and OGC timeseries API.

# Features

## Configurable via JSON / YAML

Modelling plans are set up using schema-validated YAML files. [Templates](https://github.com/jbianchi81/pydrodelta/tree/main/data/templates) and [examples](https://github.com/jbianchi81/pydrodelta/tree/main/data/plans) are provided. The [schema](https://github.com/jbianchi81/pydrodelta/tree/main/data/schemas), which follows [JSONSchema draft 2020/12](https://json-schema.org/draft/2020-12/schema) metaschema, gives the valid values and the description of each property, so that when working with an IDE with some extensions (i.e. [VS Code](https://code.visualstudio.com/) with json-schema-validator and yaml), real-time validation will be activated to assist the user.

## Simple Command line interface ([CLI](https://github.com/jbianchi81/pydrodelta/wiki/pydro-CLI))

The execution of modelling plans may be done from the command line using the [CLI](https://github.com/jbianchi81/pydrodelta/wiki/pydro-CLI) just choosing the desired command (either run-plan or run-analysis) and pointing to the desired YAML file. A set of options (which can be seen with the --help flag) may be used to generate additional outputs, such as csv files, json files, topology graphs and timeseries plots.

## Python class-based [API](https://github.com/jbianchi81/pydrodelta/wiki/pydro-API-reference)

Instead of using the CLI, a user with some Python programming skills may choose use the public [pydro classes and functions](https://github.com/jbianchi81/pydrodelta/wiki/pydro-API-reference), either from the Python console, a Jupyter notebook, a Python script or from another Python application. In this way, pydro can be integrated with other Python tools, including data import/export, statistical analysis, plotting, and other modelling tools. To store timeseries data pydro uses the popular [DataFrame](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.html) class from package pandas.

## Perform input data analysis to generate adequate model input series

Input data may be run through a series of fully configurable preprocessing steps such as:

- outliers removal
- jump detection
- missing data interpolation/extrapolation
- filling up of missing data with auxiliary series (optionally from different sources, including inline values)
- derivation/interpolation from auxiliary series applying a scale and a bias and optionally a time axis bias
- resampling to fit the required time step and time offset
- optionally, set the start date, end date and forecast date as time offset relative to the present (in years, months, days and/or hours)

## Export analysis result series

Export _curated_ timeseries in various formats for use as input in other forecasting tools

## Create a model topology by defining nodes, variables and procedures that link them

The pydro data model's root element is the __plan__, which has two main parts: the __topology__ and the __procedures__. 

![pydro-data-model-image](https://github.com/jbianchi81/pydro-data-model/blob/main/model/pydro-data-model.jpg?raw=true)

The __topology__ defines a list of __nodes__ which represent stations and basins. These nodes are identified with a _node_id_ and must contain one or many __variables__ each, which represent the hydrologic observed/simulated properties at that node (such as discharge, precipitation, etc.). They are identified with a _variable_id_ and may contain one or many ordered __series__, which contain the timestamped values. If __series__ are missing from a __variable__, it is assumed that observations are not available for said variable at said node. Additionally, __series_prono__ may be defined to represent timeseries of said variable at said node that are originated by an external modelling procedure. If __series__ are available, said __series_prono__ may be automatically fitted to the observed data by means of a linear regression. Such a procedure may be useful to extend the temporal extent of the variable into the forecast horizon so as to cover the full time domain of the __plan__. Finally, one or many __series_sim__ may be added and it is where simulated data (as a result of a __procedure__) will be stored. All series have a _series_id_ identifier which is used to read/write data from data source whether it be an alerta5DBIO instance or a csv file. 

On the other hand, __procedures__ is an ordered list of __procedure__ elements, where each one has a _procedure_id_ and a _function_. The _function_ can be any of the classes that implement the __procedure_function__ interface, such as the ones listed [below](#write-your-own-procedures-by-extending-the-procedure_function-class).

The __procedure_function__ uses a _boundaries_ dictionary that maps each procedure boundary (specific to each procedure type) to a node_id + variable_id tuple of the __topology. Similarly, a _outputs_ dictionary is used to map procedure outputs. In that way, elements in the topology get linked together with procedures. 

In addition to the boundaries + output configuration, the __procedure_function__ contains all the configuration required to run the procedure, such as:

- model parameters (calibratable parameters)
- additional, non-calibratable parameters (or model options)
- initial conditions (initial states)

The procedure sequence must be ordered so that, when it is run, the upstream nodes feed the downstream nodes with the required boundary data required for subsequent procedures until the last node of the topology is reached.

## Write your own procedures by extending the __procedure_function__ class

The __procedure_function__ class defines an informal interface for concrete procedures. It defines how the parameters, the initial states, and the boundary conditions are set, and how the output is produced. Some of the procedures already implemented are:

- difference
- linear_channel
- polynomial
- expression
- hosh4p1lnash
- linear_combination_2b
- generic_linear_channel
- hosh4p1l
- linear_combination
- gr4j
- hosh4p1luh
- linear_combination_4b
- sac_enkf
- sacramento_simplified
- grp
- junction
- muskingumchannel
- uh_linear_channel
 
# Credits

Programa de Sistemas de Información y Alerta Hidrológico

Laboratorio de Hidrología

Instituto Nacional del Agua

Ezeiza

Argentina

2024

## Contacts

- web: https://www.ina.gov.ar/siyah/index.php

- email: jbianchi@ina.gob.ar