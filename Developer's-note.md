## Developer's Note ##

**About Binning**

The binning of the GSAS file written from VULCAN is different from those from Mantid without special manipulation.

1. VULCAN VDRIVE has a standard binning such that when the data is *Point Data*, the binning is logarithm from 5000 to 50000.
2. All PyVDrive-generated workspace will have a property VDriveBin as True if a GSAS file from this workspace will have the VDRIVE standard binning.