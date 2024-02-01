# pydro command line interface (CLI)

    $ pydrodelta --help
    Usage: pydrodelta [OPTIONS] COMMAND [ARGS]...

    Options:
    --version  Show the version and exit.
    --help     Show this message and exit.

    Commands:
    run-analysis  run analysis of border conditions from topology file...
    run-plan      run plan from plan config file config_file: location of...

## run-analysis

    $ pydrodelta run-analysis --help
    Usage: pydrodelta run-analysis [OPTIONS] CONFIG_FILE

    run analysis of border conditions from topology file

    config_file: location of config file (.json or .yml)

    Options:
    -c, --csv TEXT                  Save result of analysis as .csv file
    -j, --json TEXT                 Save result of analysis to .json file
    -g, --graph_file TEXT           Print topology graph in .png file
    -p, --pivot                     Pivot output table
    -u, --upload                    Upload output to database API
    -P, --include_prono             Concatenate series_prono to output series
    -v, --verbose                   log to stdout
    -U, --upload_series_prono       upload [adusted] series_prono as pronosticos
    -o, --upload_series_output_as_prono
                                    upload series_output as pronosticos
    -V, --plot-var <INTEGER TEXT>...
                                    save plot of selected vars into pdf file
    -r, --pretty                    json pretty print
    --help                          Show this message and exit.

## run-plan 

    $ pydrodelta run-plan --help
    Usage: pydrodelta run-plan [OPTIONS] CONFIG_FILE

    run plan from plan config file

    config_file: location of plan config file (.json or .yml)

    Options:
    -c, --csv TEXT                  Save result of analysis as .csv file
    -j, --json TEXT                 Save result of analysis to .json file
    -g, --graph_file TEXT           Print topology graph in .png file
    -e, --export_corrida_json TEXT  Save result of simulation to .json file
    -E, --export_corrida_csv TEXT   Save result of simulation to .csv file
    -p, --pivot                     Pivot output table
    -u, --upload                    Upload analysis output to database API
    -P, --include_prono             Concatenate series_prono to analysis output
                                    series
    -v, --verbose                   log to stdout
    -s, --output-stats TEXT         output location for stats (json)
    -V, --plot-var <INTEGER TEXT>...
                                    save plot of selected vars into pdf file
    -r, --pretty                    json pretty print
    -a, --output-analysis TEXT      output analysis result (json)
    -q, --quiet                     quiet mode
    -U, --upload-prono              Upload simulation output to database API
    --save-upload-response TEXT     save analysis output response to this file
                                    (json)
    --help                          Show this message and exit.