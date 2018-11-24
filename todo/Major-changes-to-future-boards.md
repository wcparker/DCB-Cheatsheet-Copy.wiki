## DCB
Things need fixing in the DCB pilot boards:
- [x] Some polarities are inverted:
      `GRX_P -> RXINN`, and `GRX_N -> RXINP`.
  > Fixed on backplane
- [x] Some clock and data signals are inverted:
      `SCA0-6 -> EC_HYB_i2C_SDA_0-6`, and `SDA0-6 -> EC_HYB_i2C_SCL_0-6`.
  > Fixed on backplane
- [ ] `TXDATAVALID` is not pull up to 1.5 V.
- [ ] `3TP1,3TP2,3TP5` are inaccessible with the optical mezzanine installed.
