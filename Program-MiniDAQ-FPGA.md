## Load a firmware
This is temporary, as MiniDAQ will reprogram itself with the firmware stored on the on-board flash memory.

To load a firmware:
```
pcie40_pgm <path_to_sof_file>
```

In our MiniDAQ server, all `sof` firmware are located in:
```
$HOME/sof_files
```


## Reprogram the on-board flash memory
This is the firmware that will be loaded by default on each fresh power-on. To do so:
```
pcie40_pgm <path_to_pof_file
```

Note that here we need a `pof` file, not a `sof` file. Currently, we have some `pof` files in:
```
/opt/lhcb/daq40/firmware
```