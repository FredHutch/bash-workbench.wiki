The BASH Workbench is a simple utility to make it easier to re-run BASH
scripts with different parameters. The different types of users who are
intended to be supported by this approach include:

- Bioinformaticians who find themselves often making new BASH scripts
which are only a slight modification of ones they have used before;
- Tool developers who want to make it easier for others to run their
command-line tools;
- Non-bioinformaticians who want to more easily run community-supported
command-line tools.

The key concepts of the BASH Workbench are:

- Each analysis is run in its own folder
- We keep track of the name, description, and history of a folder by adding a simple 'index'
- Each 'tool' is a BASH script which is run with a set of user-provided parameters
- Every tool is run by a 'launcher', which can be used to configure an execution environment (e.g. Docker, SLURM, AWS)
- The parameters used to run any tool or launcher can be saved and re-used

When entering the parameters for a specific analysis, the user is provided with:

- Help text describing how to best use the parameter
- An interactive browser for file system paths
- Immediate feedback if the value does not match the expected type (string, int, float, bool, etc.)
- Multi-select menus to choose options from a list

![enter-params](https://user-images.githubusercontent.com/5215560/165967939-9ba3fdda-559f-4372-89ab-0a8dbb4af1e7.gif)

## Table of Contents

- [[Getting Started|getting-started]]
- [[Useful Commands|useful-commands]]
- [[Background|background]]
- [[Key Concepts|key-concepts]]
- [[Building Tools|building-tools]]
- [[Developer's Guide|developers-guide]]

## Open Source

The BASH Workbench is distributed with the MIT License, a short and simple
permissive license with conditions only requiring preservation of copyright
and license notices. Licensed works, modifications, and larger works may
be distributed under different terms and without source code
([ref](https://en.wikipedia.org/wiki/MIT_License)).
