### Alias

VMERGE

## Examples

  - MERGE,IPTS=22752,RUNFILE=runfile.txt,CHOPRUN=171836, BINFOLDER=/tmp
    
    * Example of RUNFILE

```
171834,171836
171837,171838
171840,171839'
```


  - MERGE,IPTS=22752,RUNLIST=171834 & 171836 & 171837 & 171838 & 171840 & 171839, RUNV=163021

## Arguments (advanced user)

### Mandatory arguments

  * IPTS: IPTS number
  * RUNFILE: Name of the file containing runs to merge

### Optional arguments

  * CHOPRUN: Run number that the all the runs will be merged to.  The default will be written to /SNS/VULCAN/IPTS-????/shared/binned_data/$CHOPRUN
  * VRUN: vanadium run number
  * BINFOLDER: user specified directory
  * RUNLIST: a list of runs to merge together.  The runs will be separated by &.