The interactive interface for the BASH Workbench uses a series of nested
menus to provide the user with a flexible set of options for managing
their data.

For some background on how the system is organized, make sure to review
the [[key concepts|key-concepts]] of the BASH Workbench. If you would
like a deeper understanding of how everything works under the hood, take
a look at the [[developer's guide|developers-guide]].

To get started using the BASH Workbench, some useful commands are:

## Index Folder

When you first start the BASH Workbench in a new folder, you are
given the option of "indexing" it. The index is saved in a small
hidden file, and allows you to keep notes on what a folder is being
used for.

![index-new-folder](https://user-images.githubusercontent.com/5215560/165975110-bec76617-688f-4daa-97bf-e2298d688aa7.gif)

## Create Subfolder

The best way to keep track of your analyses is to put each distinct
analysis in its own folder.

![create-subfolder](https://user-images.githubusercontent.com/5215560/165975159-72807c7a-8f42-4f57-9e56-b41887c277d8.gif)

## Change Directory

Without leaving the BASH Workbench, you can navigate through the
filesystem and find the right place to put your new analysis.

![change-directory](https://user-images.githubusercontent.com/5215560/165975176-9d9f0ba8-36da-48a6-8dce-6d4a63c590c4.gif)

## Download Repository

To get up and running, you will start by downloading a GitHub repository
containing a set of tools and/or launchers configured for the BASH Workbench.

![download-repository](https://user-images.githubusercontent.com/5215560/165975196-80c655a3-de54-4b67-9792-d579c7988b55.gif)

## Browse Tools and Launchers

You can look through the tools and launchers which are available
in any downloaded repositories, even saving custom parameters which
you may want to re-use in the future.

![browse-tools-launchers](https://user-images.githubusercontent.com/5215560/165975221-f9b2cc23-7fee-402a-a76c-cba51b471931.gif)

## Run a Tool

To create a new dataset you will select a tool and launcher to run and
provide entries for the parameters needed for both. Once the run has
been started, you can follow along with its progress by printing the
logs. In the example below, you can see the files being created by a
tool which runs a Nextflow workflow to align a set of microbial genes
across a small genome collection ([ref](https://github.com/FredHutch/gig-map/wiki)).

![align_genes](https://user-images.githubusercontent.com/5215560/165975290-e11037a0-e45a-4810-950a-c5501b65d484.gif)
