
## Installing the BASH Workbench

The BASH Workbench may be installed using Python3 with the following command:

```#!/bin/bash
pip3 install bash-workbench
```

or, on a shared system:

```#!/bin/bash
pip3 install --user bash-workbench
```

> If you get a warning that the folder used for installation is not in your PATH,
> one way to add it is with the following command (substituting `<FOLDER>` for the installation folder):
>
> `echo 'PATH=$PATH:<FOLDER>' >> ~/.bashrc`
>
> Then run `source ~/.bashrc` and you should be set.
>
> For more details [explore some helpful documentation online](https://linuxize.com/post/how-to-add-directory-to-path-in-linux/).

The BASH Workbench can be run in two different ways:
- As an interactive "choose-your-own-adventure" style series of menus, or
- using a command-line interface for each individual command.

## Interactive Mode

To start exploring the interactive menus, simply run the command:

```#!/bin/bash
wb
```

You will be presented with menu-based interface for organizing your
data and running new analyses. 

To get the most use from the BASH Workbench, please:

- Read over the [[Key Concepts|Key-Concepts]] of the tool, or
- Review some of the [[Useful Commands|Useful-Commands]] which it provides.

## Command-Line Mode

The command-line interface for running individual components of the BASH
Workbench can be run using the same command with additional sub-commands.
For example, the following command will download the
[bash-workbench-tools](https://github.com/FredHutch/bash-workbench-tools)
repository and import all of its **tools** and **launchers**.

```#!/bin/bash
wb add_repo --remote-name FredHutch/bash-workbench-tools
```

For a complete list of sub-commands available, print the help text (`wb --help`)
or use the tab key to populate a list of options.
