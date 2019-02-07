## Nomenclature
* **egroup**: For DCB 1 **egroup** has 2 **elinks**.
* **elink**: Atomic data transmission channel.
* **eport**: Equivalent to **elink**.

## GBTx widebus dataframe
[[https://github.com/umd-lhcb/lab-notes/blob/master/gbtx/gbtx_widebus_dataframe.png]]

From this diagram, we see that a single widebus dataframe is 120-bit (15-Byte) long, has a 4-bit header, two 2-bit control sequences, and 112-bit (14-Byte) of **elink** data, represented by **egroup 0-6** (7 of them).

[[https://github.com/umd-lhcb/lab-notes/blob/master/gbtx/gbtx_widebus_dataframe_elink_map.png]]

From this diagram, we see that **egroup 6** is always not used. Also, **3-eports** are 1.5 **egroups**---this is why we need to turn off each **elink** individually.