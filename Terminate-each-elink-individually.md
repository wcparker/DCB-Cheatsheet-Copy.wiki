## Why we want to terminate each elink individually?
Because for the depopulated DCBs on the beta and beta-SP variant backplanes, they have reduced number of elinks used. To save power (and satisfies Tom's robustness requirements), we need to turn these off.


## Can we do that?
From _GBTX manual v0.15, Table 13 (p. 26)_, we see that for each **egroup**, there are maximally **8 elinks** (Exact number depends on up link transmission rate. For our DCBs, we are using `320 Mb/s` rate, which means that there are **2 elinks** per **egroup**).

Now from _GBTX manual v0.15, Table 143 (p. 119)_, we see for each of the **egroup**, the control register (`inEportCtr19X`) are `8-bit` long, which means _supposedly_ we can control up to 8 individual **elinks** per **egroup**.

## How?
Let's take **egroup 5 and 6** as an example. To enable termination channels for these two groups, we write `0x1111` to register `0x145-146` (325-326, `inEportCtr197-198`). Note that if we write these 2-Byte out:

```
0x1     1     1     1
  ^0001 ^0001 ^0001 ^0001
```

_Supposedly_, each `0001` 4-bit controls up to **4 elinks** (1 in our particular case).