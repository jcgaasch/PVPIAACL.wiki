```r
Error in while (XI[1, j] <= 0) { :
   Missing value where TRUE/FALSE needed
```
This error occurs because the PVPIAACL functions prepare the **competence data** before feeding them into the MCMC algorithm for plausible values estimation. So if this error occurs, check your PIAAC or PIAAC-L SUFs. If you have already transformed or recoded the competence data in any way (e.g., collapsed categories of polytomous items to ensure sufficient cell frequencies), the PVPIAACL functions will throw you an error.