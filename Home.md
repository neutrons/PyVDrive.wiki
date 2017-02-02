Welcome to the PyVDrive wiki!

[Developer's note](https://github.com/neutrons/PyVDrive/wiki/Developer's-note)

**VPEAK**

VPEAK is going to process Vanadium run by removing the vanadium peaks and smoothing the spectra.


**BINNING**

1. VULCAN VDRIVE has a standard binning such that when the data is *Point Data*, the binning is logarithm from 5000 to 50000.
2. All PyVDrive-generated workspace will have a property VDriveBin as True if a GSAS file from this workspace will have the VDRIVE standard binning.