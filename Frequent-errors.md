```r
Error in while (XI[1, j] <= 0) { :
   Missing value where TRUE/FALSE needed
```
This error occurs because the PVPIAACL functions prepare the **competence data** before feeding them into the MCMC algorithm for plausible values estimation. So if this error occurs, check your PIAAC or PIAAC-L SUFs. If you have already transformed or recoded the data in any way, the PVPIAACL functions will throw you an error.