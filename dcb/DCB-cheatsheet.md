## I2C dongle info
* `blue -> DATA`
* `yellow -> CLOCK`

## To connect the I2C dongle to the master GBTx
All connections are made on the master FFC breakout board:
* `blue -> pin 8`
* `yellow -> pin 10`
* `grey -> pin 7 (GND)`

## To connect the I2C dongle to all 6 data GBTxs
See the picture below:
[[https://github.com/umd-lhcb/lab-notes/blob/master/dcb/connect_i2c_dongle_to_data_gbtxs.png]]

## To view the optical power
In MiniDAQ, open a terminal:
```
$ pcie40_commands
> 2
```
Then Navigate to Minipods 2:
[[https://github.com/umd-lhcb/lab-notes/blob/master/dcb/view_dcb_optical_power_on_minidaq.png]]

## To reset the master GBTx
All connections are made on the master FFC breakout board:
* `pin 6 -> pin 9 (GND)`

## To reset all data GBTxs
Go to **GBTx Client** -> **GBT** -> **GPIO** tab. Set **Line 6** to **Output**
and pull it low.

## To measure `TX_RDY` for data GBTx
All connections are made on the **data** FFC breakout board:
* Measure `pin 6` and `pin 36`.

## To read data GBTx power-up FSM state via MiniDAQ
Read the `0x1af` register via GBT client. Note that bits 7, 0-1 are irrelevant.
e.g. If we read a value of 55:
```
5   5
01010101
^     ^^irrelevant, discard
-> b'10101 -> d'21
```

## To read from GBLD
"GBLD" stands for "GigaBit Laser Driver". Use GBT client to do the following
things:
* First, write the I2C address of the GBLD to register 253 (`0xfd`)
	**NOTE**: The I2C address of the GBLD is `0x7e` (b'01111110).
* Then, write a dummy 1-Byte sequence to register 389 (`0x185`)

If we read the bias current (`0x17f`), we will get `0x19`. The bias current can
be computed as:
```
2 * 0.16 * <value_of_reg0x17f>
```
note that the value of register `0x19` is within range `0-255`.

## To write to GBLD
Take bias current for example:
* We need to write all GBLD registers to GBT register `0x37`, with a 7-Byte
  sequence. The default value is `0x87991988FFFF04`. To increase bias current
  to 6 mV, write `0x87992588FFFF04`.
* Write the address of GBLD, which is `0x7e` to register `0xfd`.
* Write a dummy 1-Byte to register `0x184`.

## To bring clock signal out to `TestClock` output
Connect the differential probe to pin 11, 12 on any of the *data* GBTx breakout
board, then:
* write `0xff` to registers `0x10b`, `0x159`, `0x168`.
