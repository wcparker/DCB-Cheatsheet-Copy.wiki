## Why we want to terminate each elink individually?
Because for the depopulated DCBs on the beta and gamma variant backplanes, they have reduced number of elinks used. To save power (and satisfies Tom's robustness requirements), we need to turn these off.


## Can we do that?
From _GBTX manual v0.15, Table 13 (p. 26)_, we see that for each **egroup**, there are maximally 8 **elinks** (Exact number depend on up link transmission rate. For our DCB, we are using `320 Mb/s` rate, which means that there are **2 elinks** per **egroup**).

Now from _GBTX manual v0.15, Table 143 (p. 119)_, we see for each of the **egroup**, the control register (`inEportCtr19X`) are `8-bit` long, which means _supposedly_ we can control up to 8 individual **elinks** per **egroup**.