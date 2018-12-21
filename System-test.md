System test is adopted to insure the integrity of PyVDrive.

* For PyVDRive, each github merge to master is required to pass required system test.

### Launch System Test

Under directory of PyVDrive
```
> sh pyvdrive_system_test.sh all
```

- The system tests then will be launched in the order of VBIN, CHOP, VIEW, VPEAK, MERGE and combined commands performance test.
- After a single test is done, for example VBIN or CHOP, the IPython/VDRIVE-command console will be popped out.
- Developer is required to review the output error message for each system test, which will be shown in the logs in the IPython/VDRIVE-command console UI, and close it.  Then the next system test will be started. 