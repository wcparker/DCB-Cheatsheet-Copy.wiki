## DCB
### Power:
- [x] Test the DCB with a regulator
  > DCB can be powered up normally with a heavily-modified Gen 2 regulator.
- [x] Modify capacitance on the Master SERDES rail
  > Additional capacitance has been soldered on DCB S/N 10; with the additional
  > capacitance, it now can regain lock.
- [x] Test DCB loss of lock state changes with regulator
  > Regulator didn't help.
- [ ] Test if DCB can power up reliably with regulator
- [ ] Inject noise to a DCB

### Optical:
- [x] Characterize bit error before and after cleaning a problematic VTTx.
  > We monitored optical power via MiniDAQ: Optical output power and bit error
  > rate seems to be unrelated; cleaning did not help.
- [ ] Measure temperature increase with max de-rated bias current
- [x] Disconnect DCB to MiniDAQ fiber to test if we can still program master
      GBTx registers
  > This works after Joao manually cleared up MiniDAQ firmware "buffer" (?). We
  > confirm that we can program the VTRx to increase its bias current with just
  > 1 fiber (from MiniDAQ to DCB) plugged in.

### Other:
- [ ] Blow a test fuse
- [ ] Fuse some GBTx masters to our current operation (plan to use them in slice test)
- [ ] Read out thermistors on MiniDAQ
- [ ] Measure the temperature of the whole DCB once we install heatsink
- [x] Evaluation yield: Commission all 14 DCBs and perform PRBS test
  > 2 out of 14 would lose connection to the MiniDAQ. The rest seem fine.
  > Cosmetic damages on 3 boards.
