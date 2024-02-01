# Intoduction

## Purpose and goals

This application is intended to serve as a multi-model, data-agnostic, multi-platform, hydrologic modelling tool for well trained hydrologists with considerable computer skills. While it is customized to use [alerta5DBIO](https://github.com/jbianchi81/alerta5DBIO) API as the data source, its agnostic design allows the use of simple csv, json or yaml files as input/output. In the future, additional data source types may be added, such as WaterML 2.0 and OGC timeseries API.

## Features

### Configurable via JSON / YAML

Modelling plans are set up using schema-validated YAML files. Templates and example plans are provided. The schema, which follows [JSONSchema draft 2020/12](https://json-schema.org/draft/2020-12/schema) metaschema, gives the valid values and the description of each property, and when editing with an IDE with some extensions (i.e. [VS Code](https://code.visualstudio.com/) with json-schema-validator and yaml), real-time validation will be activated to assist the user.

### Simple Command line interface (CLI)

The execution of modelling plans may be done from the command line using the CLI just choosing the desired command (either run-plan or run-analysis) and pointing to the desired YAML file. A set of options (which can be seen with the --help flag) may be used to generate additional outputs, such as csv files, json files, topology graphs and timeseries plots.

### Perform input data analysis to generate adequate model input series

Input data may be run through a series of fully configurable preprocessing steps such as:

- outliers removal
- jump detection
- missing data interpolation/extrapolation
- filling up of missing data with auxiliary series (optionally from different sources, including inline values)
- derivation/interpolation from auxiliary series applying a scale and a bias and optionally a time axis bias
- resampling to fit the required time step and time offset
- optionally, set the start date, end date and forecast date as time offset relative to the present (in years, months, days and/or hours)

### 
