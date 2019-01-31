## Brief Description

The _Peak Processing_ UI is the GUI in PyVDrive supporting peak processing, including but not being limited to
 1. picking single peaks
 2. processing vanadium spectrum
 3. single peak fitting (near future) 

## How to launch

On SNS's analysis cluster, 
1. launch a terminal
2. execute
   ```
   > vulcan.pyvdrive -p
   ```
3. then this UI will be launched.

## How to select single peaks

VDRIVE requires a GAS-compatible single peak file to do single peak fitting.  Here introduces the workflow to select and export peaks.

- Step 1 ![Step 1](https://github.com/neutrons/PyVDrive/blob/master/docs/source/images/1_choose_gsas.png)

- Step 2 ![Step 2](https://github.com/neutrons/PyVDrive/blob/master/docs/source/images/2_enter_peak_pick_mode.png)

- Step 3 ![Step 3](https://github.com/neutrons/PyVDrive/blob/master/docs/source/images/3_select_peaks.png)

- Step 3 ![Step 4](https://github.com/neutrons/PyVDrive/blob/master/docs/source/images/4_group_peaks.png.png)

- Step 3 ![Step 5](https://github.com/neutrons/PyVDrive/blob/master/docs/source/images/5_edit_peak_info.png)