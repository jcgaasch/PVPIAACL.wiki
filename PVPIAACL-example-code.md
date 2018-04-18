```r 
rm(list = ls())
.rs.restartR()

# ---------------------------------------------------------------------
# Using PVPIAACL: Example code
# ---------------------------------------------------------------------

# ---------------------------------------------------------------------
# Installation of the package
# ---------------------------------------------------------------------

# Installation of PVPIAACL
if (!require('devtools')) install.packages('devtools')
devtools::install_github('jcgaasch/PVPIAACL')

# Further, a package to read in foreign data formats is necessary
# for the conditioning model;
# In the following, the package 'haven' is used.

# ---------------------------------------------------------------------
# Data preparation of conditioning variables
# ---------------------------------------------------------------------

# If preferred, the conditioning variables can be prepared in a
# statistical programme other than R and read in afterwards.

# The conditioning data must contain the sequential ID of the
# participants. The variable's name must be 'seqid'.

# The basic background specification ensuring model-based
# weighting can be specified in R as follows:
# Basis specification:
# 'AGE_R', 'GENDER_R', 'C_D05', 'I_Q08', 'J_Q01_C', 'J_Q03a',
# 'NATIVESPEAKER', 'MONTHLYINCPR', 'Federal_state', 'GKPOL', 'PARED',
# 'IMGEN', 'EDCAT8'

# Read in PIAAC file
path <- 'file path to PIAAC data/'
piaac <- haven::read_dta(file = paste0(path, 'ZA5845_v2-0-0.dta'))

# Select basic specification
X <- piaac[, c('SEQID', 'AGE_R', 'GENDER_R', 'C_D05', 'I_Q08',
               'J_Q01_C', 'J_Q03a', 'NATIVESPEAKER', 'MONTHLYINCPR',
               'Federal_state', 'GKPOL', 'PARED', 'IMGEN', 'EDCAT8')]
# Sequential ID in lowercase letters
names(X)[1] <- 'seqid'

# Descriptive statistics
psych::describe(X)

# Percentage of missing values per item
round(colMeans(is.na(X)), 4)*100



# ---------------------------------------------------------------------
# Estimation of Plausible Values
# ---------------------------------------------------------------------

# load PVPIAACL
library(PVPIAACL)

# If not already done for data preparation, read in conditioning data.
# Specify path to competence test data.
path <- 'file path to PIAAC and PIAAC-L competence data/'

# Estimate plausible values for PIAAC literacy, numeracy and problem
# solving.
piaac_lit_num_ps <- litnumps12(path = path, X = X)

# Estimate longitudinal plausible values for PIAAC and PIAAC-L
# literacy and numeracy.
piaacl_lit_num <- litnum1215(path = path, X = X)

# Estimate plausible values for PIAAC-L anchor persons (literacy,
# numeracy) and partners (reading, mathematics).
# The conditioning variables for the anchor persons and their
# partners have to be given separately to the function.
# Also, the ID variable has to be changed from 'seqid' to
# 'pnrfestid':
piaacl <- haven::read_dta(file = paste0(path, 'ZA5989_Persons_15_v3-0-0.dta'))
piaacl <- piaacl[, c('seqid', 'pnrfestid')]
Xanchor <- merge(piaacl, X)
Xanchor <- Xanchor[, -1]
piaacl_anchor_partner <- anchorpartner15(path = path,
                                         Xanchor = Xanchor,
                                         Xpartner = NULL)

# All functions return a list that consists of one data frame per
# set of estimated plausible values. Next to the plausible values
# the data frames contain the imputed conditioning variables that
# where used to estimate the respective plausible values.
# The data frames are also saved in separate Stata files in the
# directory specified by path.
# Please note that all analyses have to be conducted considering
# the survey design of the data and that the data is now multiply
# imputed.

# Save the R object
save(piaac_lit_num_ps, X,
     file = paste0(path, 'PVs_PVPIAACL.RData'))

# clear the environment and quit R
rm(list = ls())
q()
```