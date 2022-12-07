#install.packages("here") #<- install once for location of the files!
library(here) #<- for Location of the files!
#install.packages("pastecs")
#(pastecs)

#getwd() <-always starts at this level here!
#here("data", "quarterly-data-us-mortgage.csv") #<- example for subfolder data, file quarterly-data-us-mortgage.csv

DS <- read.table(here("data", "quarterly-data-us-mortgage.csv"), sep=",", quote=",", comment.char="", na.strings = "NA", colClasses = NA)
View(DS)