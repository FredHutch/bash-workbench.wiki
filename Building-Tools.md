Building your own tool or launcher for the BASH Workbench should be as easy
as making a BASH script, and then making a list of the parameters that it needs.

## Tools and Launchers: What's the difference?

Put simply, launchers are used to run tools. This layer of complexity was
built into the BASH Workbench to make it possible to write tools which can
be run in different environments.

With the advent of modern workflow language tools like Snakemake, Cromwell,
and Nextflow, it is possible to write a single workflow which can be executed
in different systems (local, SLURM, AWS, GCP, Azure, etc.) simply by changing
a configuration file. The BASH Workbench supports this type of portability
with tools that contain workflows, and launchers that provide the configuration
used to run the workflow.

If this layer of abstraction is not useful, feel free to use somethihng like the `base`
launcher in [FredHutch/bash-workbench-tools](https://github.com/FredHutch/bash-workbench-tools/tree/main/._wb/launcher/base),
which simply runs the tool you select.

Ideally, tools and launchers can make your life easier by separating different
layers of code into their most easily reusable elements.

## Adding to a GitHub repository

The easiest way to share tools for the BASH Workbench is to put them in a
GitHub repository. To avoid getting in the way of any existing code, the
BASH Workbench will only look for tools and launchers in the `._wb/` directory.

Each tool goes in its own folder: `._wb/tool/<NAME>`

And each launcher similarly goes in its own folder: `._wb/launcher/<NAME>`

## Files: `run.sh` and `config.json`

Only two files are required for any tool or launcher, `run.sh` and `config.json`.
However, you can add any additional files that you want. _All_ of the files in the
asset folder will be copied to the `._wb/tool/` (or `._wb/launcher/`) subfolder of
the dataset when it is run (which can be useful).

## Asset Configuration

The `config.json` file contains the description of the tool or launcher, as well
as a list of all of the parameters that it uses.

### JSON Schema 
When making this file, it is very helpful to use a text editor which supports the
use of JSON Schemas (such as VS Code). By adding a reference to the BASH Workbench
schema, you get helpful tips that help jog your memory and prevent typos.

To use the JSON schema, simply start your `config.json` with:

```
{
    "$schema": "https://raw.githubusercontent.com/FredHutch/bash-workbench/main/docs/schema.json"
}
```

![json-schema](https://user-images.githubusercontent.com/5215560/166066331-38739fbf-8eb3-4171-b91e-533efe202341.gif)

### Configuration Syntax

The asset configuration contains three top-level items:

- `name`: The name of the tool or launcher
- `description`: A description of what it does
- `args`: All of the parameters which are used to run the tool or launcher

Each element in `args` may contain:

- `help`: Help text for a single parameter
- `wb_type`: The variable type required by the parameter, one of `string`, `file`, `folder`, `select`, `integer`, `float`, `password`, or `bool`
- `wb_choices`: List of possible choices for `select` type parameters (e.g. `['a', 'b', 'c']`)
- `wb_env`: If provided, the parameter value will be added to the execution environment with this key (optional)
- `default`: Default value (optional)
- `required`: Flag indicating whether the parameter is required for running the tool or launcher (`true` or `false`)

## Run Script

The `run.sh` file is a BASH script which is run when the tool or launcher starts.

### Available Files

When the run script is launched, a number of files are set up in the working
directory by the BASH Workbench:

- `._wb/helpers/run_tool`: Wrapper script used to launch the tool
- `._wb/helpers/run_launcher`: Wrapper script used to launch the launcher
- `._wb/helpers/set_dataset_attribute`: Helper script which allows you to set an attribute in the dataset index JSON

And for each of the `ASSET` values: `tool` and `launcher`
- `._wb/$ASSET/params.json`: The parameters which were selected by the user for running the ASSET
- `._wb/$ASSET/run.sh`: The run script for the ASSET
- `._wb/$ASSET/config.json`: The configuration for the ASSET
- `._wb/$ASSET/env`: A list of environment variables which were defined using the `wb_env` parameter configuration option
- `._wb/$ASSET/*`: Any other files which were saved to the ASSET directory in the source repository

### For Launchers

The only requirement for a launcher is that it must launch the tool using the
helper script `._wb/helpers/run_tool`

### Environment Variables

In addition to the environment variables which are set up with the `wb_env` parameter,
the run script has access to the environment variables `TOOL_REPO` and `LAUNCHER_REPO`.
Each of those variables are populated with the absolute path of the cloned repository
which contains the tool and launcher, respectively. This allows the tool developer to
reference files which are located in the repository outside of the specific folder
for the tool or launcher.

## Custom Commands

When viewing the logs of a dataset, the user has the option of executing any custom
commands which have been set up by placing an executable in the `._wb/bin/` directory.

In other words, any file created in `._wb/bin/` by a tool or launcher can be used
to execute custom commands in the working directory. This may be useful for interrupting
or modifying the execution of an ongoing process without having to leave the workbench
environment.
