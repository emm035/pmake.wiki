# `pmake.yml`/`pmake.json`
To use PMake, create a PMake configuration file (`pmake.yml` or `pmake.json`) in the root directory of the project. The format of the file is described below:

## groups (required):
`groups` describes the groups of build directives to be run in parallel. This means it is a list of lists, where the inner group contains objects with a `tag` and `directive` property.

- #### tag (required)
    `tag` is the string to be printed on the left side of the logger

- #### directive (required)
    `directive` is the name of the build task (specified in `directives`) that should be run

## directives (required)
Directives are the components of the build process. Each directive describes a set of commands that should be run _synchronously_. Each directive within `directives` must be named (as in a dictionary). The properties below are members of each directive

- #### path (optional)
    The path to the directory to run the directive from (relative to the root of the project)

- #### log_file (optional)
    The log file to redirect to (if not specified, directive output will be sent to `/dev/null`)

- #### run (required)
    A list of commands that should be run as a part of the directive. __NOTE:__ Piping will NOT work, due to each task being run in a subshell

    - ###### cmd (required)
        The command that should be run. Any program that is described in the `require` section can be called by its key. For example, if there is a variable named `build_tool` in the requirements, `{build_tool} package` is a valid command

    - ###### msg (required)
        The message to be shown by the live logger while the given command is running

- #### require (optional)
    A dictionary of required variables for the directive that need to be installed on the given machine. The value for each key is an object with an `opts` and `err` property. This program will then be able to be called using the key it was given in `require`

    - ###### opts (required)
        A list of programs that are able to be used interchangeably (i.e. NPM, and yarn). If one of the programs is not installed, the directive will fail.

    - ###### err (required)
        The error message to display if none of the programs found in `opts` is installed