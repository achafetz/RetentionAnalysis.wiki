### Psuedo coding for R analysis

District Names Crosswalk
- import district crosswalk file

AIS data
- import AIS data
- merge AIS with district names [(due to mismatch)](https://github.com/achafetz/RetentionAnalysis/wiki/Botswana-Districts) 
- aggregate data to district level
- recreate percent variable for aggregated districts

EA data
- import PEPFAR FY16 expenditure data
- keep only district level totals for retention expenditures
   -  `national_sub_unit datim_snu_id cbcts_lnkg_exp cbcts_rtnadhr_exp fbcts_loaded_tot`
- merge with district crosswalk file

MER data
- import ICPI Fact View FY16 Q4 data
- keep if `operatingunit` = Boswana and `indicator` = `TX_RET` (numerator & denominator)
- aggregate to district level
- reshape wide
- create retention percentage by district

IMPATT data
- import ICPI IMPATT data 
- keep if `operatingunit` = Boswana and `indicator` = `PLHIV` & `TX_CURR_SUBNAT`
- reshape wide

Merge & Analyze
- merge all datasets together
- perform logit regression using survey, expenditure, and results data


### Notes
[dyplr cheat sheet](https://www.rstudio.com/wp-content/uploads/2015/02/data-wrangling-cheatsheet.pdf)

initial code:
~~~~
setwd("/Users/Aaron/Desktop/RetentionAnalysis/Data/")
aisdata <- read.csv("BWA AIS relevant data.csv", header=TRUE, sep=",")
crosswalk <- read.csv("District Crosswalk.csv", header = TRUE, sep = ",")

#rename for merge
names(aisdata)[1] <- "ais_districts"

library("tidyverse")

aisdata <- dplyr::full_join(aisdata, crosswalk, by = "ais_districts")

new <- dplyr::summarise_each(aisdata, funs(sum))

aisdata %>%
    group_by(district) %>%
    summarise_each(funs(toString))
~~~~
 