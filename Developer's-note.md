# Code Quality Assurance

## System test

[System test](https://github.com/neutrons/PyVDrive/wiki/System-test) is adopted to insure the integrity of **PyVDrive**.
Every merge to master is required to pass system test.


# Developer's note

## Working with VDRIVE

PyVDrive, in current phase, is mainly in charge of VULCAN's data reduction.
Its outputs shall be acceptable by VDRIVE,
whose main functionality is engineering data analysis.

The details about the seamless connection between these two software is described [here](https://github.com/neutrons/PyVDrive/wiki/Working-with-VDRIVE).

## Mantid Workspace Related Issues ##

### Binning

The binning of the GSAS file written from VULCAN is different from those from Mantid without special manipulation.

1. VULCAN VDRIVE has a standard binning such that when the data is *Point Data*, the binning is logarithm from 5000 to 50000.
2. All PyVDrive-generated workspace will have a property VDriveBin as True if a GSAS file from this workspace will have the VDRIVE standard binning.

Refer to [issue #62](https://github.com/neutrons/PyVDrive/issues/62)

**Point data and Histogram**

Most the algorithms in Mantid require that the input workspaces are histogram.
Plotting tool need input vector X and vector Y have the same length, i.e., from a point data workspace.

If the workspace has logarithm binning, then the Mantid algorithms pair, ConvertToHistogram() and ConvertToPointData(), cannot return a workspace with the exactly same binning.

## GUI

### Overview

**Chopping Data**

 * Chop a run by
  + time
  + sample log value
  + arbitrary time segments
 * Save the chopped data to NeXus files;
 * Reduce the chopped data and save to GSAS files;
 * Set up time segments from plotted sample log interactively;
 * Visualize chopped and reduced data;

### Event filtering (data chopping) assistant UI

 - [ ] Use case 1: switch to _manual mode_ and there is no previously selected or loaded slicers
   - remove all the highlighted slicers on sample log
   - show the slicer table

- [ ] Use case 2: switch to _manual mode_ and there is previously selected or loaded slicers
   - remove all the highlighted slicers on sample log
   - show the slicer table
   - draw slicers (indicators) on graph

- [ ] Use case 3: switch from _manual mode_ to others
   -  remove all the slicers (indicators) on graph