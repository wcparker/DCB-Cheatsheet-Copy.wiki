We plan to do the following things for the standalone bench DCB testing:

- Visual inspection for all related components
- Configure DCB and Opt. Mezz. jumpers
- Program the DCB master and all 6 data GBTxs (use `master.txt`,
  `slave-Tx.txt`).
- Measure the total idle power consumption.
- Measure the SLVS **voltage** of the 5 exposed test points.
- Do PRBS with default GBLD current setting for more than 8 hours (with
  `slave-Tx-wrong_termination.txt`).
- Test if a DCB can regain its lock with all 6 data GBTxs programmed.
