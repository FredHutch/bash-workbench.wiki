
The BASH Workbench makes it easier to manage and manipulate an existing filesystem, and does not require that any data is moved to a dedicated location.
By using a dedicated subfolder `._wb/` (for 'workbench'), the Workbench can annotate any existing folder and store associated metadata in-place.
It is important to remember that this metadata is visible to anyone who has permission to view the contents of this folder.
In other words, if one Workbench user creates or imports a dataset it will be visible to any other Workbench user who has access to that folder.
The process of sharing data between users is thereby entirely managed by the file system access permissions, and not by the Workbench.

Relying on the file system for user authorization and file management is a core principle of the BASH Workbench.
Rather than storing user-level permissions in a separate database, the Workbench simply mirrors the permissions which have been granted to each user by the underlying file system (or object storage). Administrators have been successfully maintaining multitenant computing clusters for years, and there's no need to reinvent that particular wheel.

### Dataset Annotation

Every **dataset** folder contains a file `._wb/index.json` which contains any metadata annotating that folder.
The index JSON is structured as a set of key-value pairs, for example:
```
{
"uuid": "cb16a629-4eda-4da0-9d10-65e3ad7388f9",
"created_at": "2022-02-14 23:00:14",
"tags": {},
"tool": "make_tar_gz",
"launcher": "base",
"name": "Example Dataset",
"description": "Longer description used to describe the contents of the example dataset."
}
```

This file is created whenever the Workbench indexes a folder, and may be modified directly by the workbench, by any **tool**, or by any user with permission.

Useful elements of the folder attributes JSON may include:
- `description`: Free text allowing the user to describe the contents of the **dataset** or **collection**;
- `name`: Name displayed for the folder in the Workbench which is initially populated as the folder name, but can be edited without changing any file locations;
- `tags`: Nested dictionary of key-value pairs which can be used to quickly search and filter datasets across collections.

### Home Folder

The environment of each user is managed by updating the contents of their `HOME_FOLDER`.
By default, the `HOME_FOLDER` for each user is located inside the home directory within
the folder `~/._workbench/default/`.

The location of the BASH Workbench `HOME_FOLDER` may be modified using two variables:
- The "base folder" (default: `~/.workbench`) may be modified with the command line flag `--base-folder` or the environment variable `$WB_BASE`; and
- The "profile" (default: `default`) which may be modified with the command line flag `--profile` or the environment variable `$WB_PROFILE`. 

In both cases the command line flag takes precedence over the environment variable.

This configuration is intended to allow a single user can create additional `profile` 
folders (e.g. `$HOME/._workbench/demo`) to maintain alternate environments in the 
Workbench containing different sets of **datasets**, **tools** and **launchers**.

The profile home folder contains:

 - `data/`: Contains symlinks to the **datasets** which may be located in different parts of a larger filesystem;
 - `params/`: Contains the saved settings used to run any **tools** or **launchers**.
 - `repositories/`: Contains any external code repositories which contain **tools** and **launchers** that have been imported by the user.

### Repositories

All of the **tools** and **launchers** used by the BASH Workbench are intended to
be saved and shared in code repositories.
Any code repository may be used for this purpose by adding content to the top-level
directories `._wb/tool/` and/or `._wb/launcher/`.
Repositories can be added to the BASH Workbench for a single user by using built-in
utilities provided for either:
- (a) cloning a repository directly to the `<HOME>/repositories/` folder, or
- (b) creating a symlink in `<HOME>/repositories/` to a repository which has previously
been cloned to another location in the filesystem.

### Tools

Each tool must consist of (1) a JSON file defining the files and parameters used as input (`config.json`), and (2) an executable script which runs an appropriate analysis based on those inputs (`run.sh`).
Each of those files are located within a **repository** folder under the `tool/` folder in a subfolder named for the tool.

```
<HOME_FOLDER>/repositories/<REPO_NAME>/._wb/tool/<TOOL_NAME>/config.json
<HOME_FOLDER>/repositories/<REPO_NAME>/._wb/tool/<TOOL_NAME>/run.sh
```

### Launchers

Each launcher must consist of (1) a JSON file defining the files and parameters used as input (`config.json`), and (2) an executable script which invokes the helper script `run_tool`, which invokes the tool's run script while capturing all logs and error messages.
Each of those files are located within a **repository** folder under the `launcher/` folder in a subfolder named for the launcher.

```
<HOME_FOLDER>/repositories/<REPO_NAME>/._wb/launcher/<LAUNCHER_NAME>/config.json
<HOME_FOLDER>/repositories/<REPO_NAME>/._wb/launcher/<LAUNCHER_NAME>/run.sh
```

### Referencing Tools and Launchers

When a **repository** has been cloned by the BASH Workbench, it will be referenced
by a combination of the organization and repository names (in case there are two
repositories with the same name from two different organizations). For example,
the repository [FredHutch/bash-workbench-tools](https://github.com/FredHutch/bash-workbench-tools)
will be cloned to `<HOME_FOLDER>/repositories/FredHutch_bash-workbench-tools`
and referenced by the user with the name `FredHutch_bash-workbench-tools`.

When a **repository** has been linked into the BASH Workbench from another location
in the filesystem, the user may select any name for it to be referenced by.

Each **tool** or **launcher** is referenced by a combination of its repository and name.

For example, when a user runs the **tool** `FredHutch_bash-workbench-tools/make_tar_gz`, it will reference the tool which is configured within `<HOME_FOLDER>/repositories/FredHutch_bash-workbench-tools/._wb/tool/make_tar_gz/`

With this approach, it should be possible to distribute the **tools** and **launchers** needed to run a particular analysis by anyone using the BASH Workbench.

## Testing

To run the test suite configured in `tests/cli.bats`, use the [act](https://github.com/nektos/act)
utility to run the GitHub Actions (configured in `.github/workflows/ci.yaml`).
After installing `act`, the testing suite can be invoked with `act push`.

## Contributing

The BASH Workbench is intended to be an open project which benefits a broad community
of users. Contributions are welcome from any developer in the form of PRs on
[this](https://github.com/FredHutch/bash-workbench) repository.
If you have an interest in contributing, please get in touch or start an
[issue](https://github.com/FredHutch/bash-workbench/issues) to discuss and make
sure that the contribution fits into the larger development landscape.

The major areas in which this project could helpfully be supported moving forward
include:

- Configuring additional repositories with **tools** and **launchers** which are most useful to users;
- Adding support for more convenient user interfaces, e.g. a textual user interface built on something like [npyscreen](https://npyscreen.readthedocs.io/) or [textual](https://github.com/Textualize/textual/);
- Adding support for other filesystems, e.g. cloud computing platforms, both in terms of stand-along **launchers** as well as built-in adapters for managing **datasets** located in object storage.
