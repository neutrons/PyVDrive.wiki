PyVDRive provides a graphic user interface to help users to chop runs by time, by certain sample log value or by arbitrary selection.

It also provides visualization of sample logs.

On SNS's analysis cluster, 
1. launch a terminal
2. execute
   ```
   > vulcan.pyvdrive -c
   ```
3. then this UI will be launched.

## How to select single peaks

VDRIVE requires a GAS-compatible single peak file to do single peak fitting.  Here introduces the workflow to select and export peaks.

- Load Data (raw NeXus) 
  
 - ![Step 1](https://github.com/neutrons/PyVDrive/blob/master/docs/source/images/chop_view/chop_01_load_data.png)

- Plot sample log to slice against 
  ![Step 2](https://github.com/neutrons/PyVDrive/blob/master/docs/source/images/chop_view/chop_02_view_logs.png)