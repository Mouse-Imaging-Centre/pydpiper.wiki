The registration chain is a image registration pipeline perfectly suited to deal with longitudinal data.

# Running a pipeline

TODO: 
* add information about what the input is in this example
* explain difference first level and second level


# Analyzing a pipeline
When your pipeline is finished, a comma separated values (csv) file is generated that can directly be used in R to analyze your data. 

## Cross-sectional analysis
The first thing you might want to do is analyze the differences at each of the time points in your data. You can do that as follows:

```
# rc is short for registration chain 
# load the analysis csv
rc_data_temp <- read.csv("[pipe_name]_analysis_files.csv")

# combine the csv file that was used for the registration chain pipeline and the analysis file that was produced
library(dplyr)
rc_input_csv <- read.csv("registration_chain_csv_file.csv")
rc_data <- full_join(rc_data_temp, rc_input_csv, by=c("subject_id", "timepoint"))

#
# Analyze the first level
#
# in this example those are the 9 time points, we'll show only one here
rc_data_p65 <- subset(rc_data, rc_data$timepoint == 65)
```