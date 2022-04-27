
To describe the behavior of the BASH Workbench, we will use the terminology of a local filesystem (files, folders, etc.).
However, the core concepts are easily extensible to object storage systems hosted by cloud service providers.
The underlying code used by the BASH Workbench includes adapters for each type of storage, and can conceptually be extended to any file-based data storage system.

### Dataset

A **dataset** is a folder containing any number of files or subfolders.
**Datasets** can be created by the BASH Workbench as the output of a **tool**, or by simply indexing the contents of an existing folder.

### Tool Repositories

The BASH Workbench keeps track of a collection of **repositories** which contain **tools**. Each **tool** consists of a shell script which can be run on a defined set of file and/or parameter inputs.

### Launchers

The way in which a particular set of **tools** can be executed on a type of computational system is defined as a **launcher**.
For example, a single **tool** may be run on a laptop, SLURM cluster, or in the cloud by using a different **launcher** for each.
The **launcher** makes it easier for a user to re-use a job submission script and associated parameters across a collection of **tools**.

### Parameters

When using a **tool** or **launcher**, a user may want to re-use the settings or **parameters** across multiple **datasets**.
Some examples of **parameters** that a user may wish to save and re-use with the BASH Workbench may be the location of a folder
used to save temporary files, or the username associated with a SLURM account.
