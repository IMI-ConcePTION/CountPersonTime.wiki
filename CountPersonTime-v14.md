# CountPersonTime v14

## Context

CreatePersonTime is meant to be used in studies where incidence rates of one or more events must be computed across years, months and possibly across strata of categorical variables such as age band and/or sex. 

## Purpose
CreatePersonTime takes as input a dataset where disjoint observation windows per person are recorded with time-dependent variables. At the time when this function is called, all the persons meeting exclusion criteria (eg persons having had the event during the look-back period) must have been already discarded. Still, the person-time of persons in the study can be included entirely. The function splits the person-time of each person, discards person-time that is outside of the study period, and labels the remaining period with calendar years (or months or days) according to (possibly time-dependent) categorical variables; moreover, it computes person-time per each of the events of interest, by applying censoring after the first occurrence of the event until the end of the person's spells or until the end of a grace period, and indicates whether an event is observed.

Note that:
-	Events that occurred _before_ the start of the study, or _before_ the person enters the study, will indicate that that person should not contribute to person-time at risk for that event, but they will not be counted as ‘events’.
-	In particular, if an event is _after_ the start of the study but _before_ the person enters the study, this event will not be counted as an observed event (because it happens before the person enters the study) but it will be used to set to 0 the time that this subject contributes to the person-time at risk for that event.

## Input

- Structure of input data: 
  - a “time” dataset with:
    - a person identifier
    - start and end date of validity of the information of each record
    - birth date of the person(optional); if multiple records for the same person are available, this date should be the same
    - a list of (possibly time-dependent) variables (optional)
  - an “events” dataset with:
    - the person identifier
    - a variable date
    - a variable containing the name of the event
<i>Note that in the “time” dataset, the time intervals cannot overlap; whenever a time-dependent variable changes value, this needs to be recorded in a separate record</i>

- Main parameters
  - **Dataset_events (str)**: name of the data.table dataset containing events: it must be in memory
  - **Dataset (str)**: name of the data.table dataset containing times: it must be in memory
  - **Person_id (str)**: name of the variable containing the identifier of the person in both datasets
  - **Start_study_time (str)**: date when the study starts, indicated as a string in format YYYYMMDD; if increment is ‘yearly’ this must be January 1st, if increment is ‘monthly’ this must be the 1st of a month,  if increment is ‘week’ and this is not a Monday, then the first week is lasting less than 7 days and the corresponding value in the output is marked with an asterisk
  - **End_study_time (str)**: date when the study ends, indicated as a string in format YYYYMMDD; if increment is ‘year’ this must be December 31st, if  increment is ‘month’ this must be the end of a month,  if increment is ‘week’ and this is not a Sunday, then the last week is lasting less than 7 days and the corresponding value in the output is marked with an asterisk 
  - **Start_date (str)**:  variable name of the -dataset- containing the date when the information recorded in record starts to be valid
  - **End_date (str)**:  variable name of the -dataset- containing the date when the information recorded in the record ends to be valid; if this is missing, end_study_time is assumed to be the end of the record; end_record must be a date occurring after start_date; the same person cannot have overlapping intervals  start_date - end_date
  - **Birth_date (str)**: (optional) variable name containing the birth date of the person; if this s specified, the option agebands is required
  - **Strata (list of strings)**: (optional) list of variable names, each associated to a categorical variable
  - **Outcomes_nrec (list of strings)**: list of variable names, each associated to an event; each variable contains the first date when an event occurred to a person; the value must be the same across all the records of the same person; each variable is treated as recurrent: after a grace period specified in the option **Rec_period persons** with the event return to be at risk
  - **Outcomes_rec (list of strings)**: list of variable names, each associated to an event; each variable contains the first date when an event occurred to a person; the value must be the same across all the records of the same person; each variable is treated as not recurrent: a person with the event will be censored until the end of the study_period
  - **Rec_period (list of integer)**: list of grace periods to be applied to each variable defined in **Outcomes_nrec**
  - **Name_event (str)**: name of the variable of dataset_events containing  the label of the events to be observed
  - **Date_event (str)**: name of the variable of dataset_events containing  the date of the events to be observed
  - **Age_bands (list of integers)**: (optional, but required if birth_date is specified) list of integers representing the left limit of age bands: eg c(0,20,40,80) means 0-19, 20-29,40-79,80+(the last is missing if include_remaning_ages=FALSE)
  - **Unit_of_age (list of strings ’days’, ‘months’ ,’years’)**: (optional) list of as many strings as the agebands list. It specifies whether the corresponding ageband is expressed in days, months, or years. If this parameter is not specified, ‘years’ is assumed for all agebands
  - **Increment (year/month/week/day)**: across which timeframe rates need to be computed from start_study_time to end_study_time
  - **include_remaning_ages (bool)**: (optional) default TRUE: if TRUE, an additional ageband is created, containing all ages after the last one 
  - **Aggregate (bool)**: (optional) default TRUE: if TRUE, the persontime of all events and overall, as well as the number of events, are aggregated per timeframe and, if specified, by agebands and/or strata
  - **print (bool)**: (optional) default FALSE: print additional messages to the console
  - **check_overlap (bool)**: (optional) default TRUE: if FALSE disables the check regarding overlapping time intervals within each person
  - **intermediate_folder (str)**: (optional): the path of the folder where to store intermediate datasets. To be used in conjunction with options **save_or_load** or **split_by**.
  - **save_or_load (str)**: (optional) default TRUE: save the intermediate dataset of the population after cleaning but before the calculation of the person-time. Useful in case there are multiple calls to the same dataset specified in the parameter **Dataset**. Possible values are "save" and "load"
  - **split_by (list)**: (optional) default TRUE: computation of the function is split using parameters defined inside this option. 
It is possible to specify "str" or "int" (or inclusive):
    - str: names of 1+ variables defined in strata
    - int: number of splits of the study time (e.g. period 2010-2019 with split_by = 5 will be computed in 5 splits of 2 years before aggregating the results)

##	Action
- Remove records of the dataset that don’t overlap the window between start_study_time and end_study_time
- Check all the assumptions are correct, otherwise throw an error
- Associate each person with their ageband in all the observations, if there are multiple agebands create as many records as are the agebands, with start and end dates of each record corresponding to the birthdays
- Split person time in time frames
- Merge the dataset_events with the dataset, by imposing that person_id coincide, and that date_event is in the person-time 
- For each event generate a binary variable which is 1 in the record where the outcome occurs
- Create length of person time observed in general and for each outcome
- If requested, aggregate

##	Structure of output
- If **aggregate** is FALSE:
  - person identifier (same name as in the input)
  - timeframe: 
    - if timeframe was ‘yearly’ this, this contains the list of calendar years from start_study_time to end_study_time; 
    - if timeframe was ‘monthly’ this, this contains the list of calendar months from start_study_time to end_study_time; 
    - if timeframe was ‘weekly’ this, this contains the list of calendar weeks from start_study_time to end_study_time; 
    - if timeframe was ‘daily’ this, this contains the list of days from start_study_time to end_study_time
  - strata (if specified): contains the values of the strata observed by the person in the timeframes
  - ageband (if specified): contains the values of the agebands observed by the person in the timeframes
  - persontime: contains the overall person-time of the person in that timeframe in those strata/agebands; unit of person-time is always days
  - persontime for each outcome: contains the person-time of the person in that timeframe in those strata/agebands, considering that outcome as a censoring criterion; 
  - a binary variable for each outcome, named as the corresponding outcome, containing 1 if the person experienced the outcome at the end of that timeframe

- If **aggregate** is TRUE:
  - The same as before, but person-time variables are aggregated per timeframe and, if specified, per ageband and/or strata

## Example

- Input: **dataset**

| person_id | start       | end        | dob        | gender|
| ----------|-------------|------------|------------|-------|
| P001      | 1999-03-25  | 2018-09-03 | 1999-03-25 | F     |
| P002      | 2015-11-12  |            | 1980-12-03 | F     |


- Input: **dataset_events**

| person_id| name_event | date_event|
| ---------|------------|-----------|
| P002     |outcome1    | 2017-06-26|

```
output_dataset <- CreatePersonTime(Dataset=”dataset”,
                                   Dataset_events=”dataset_events”,
                                   Person_id=”person_id”, 
                                   Start_date=”start”, 
                                   End_date=”end”, 
                                   Start_study_time=”2015-01-01”,
                                   End_study_time=”2019-12-31”,
                                   Name_event=”name_event”,
                                   Date_event=”date_event”,
                                   Strata=c(“gender”),
                                   Increment=”year”,
                                   Birth_date=”dob”,
                                   Agebands=c(0,18,45,65),
                                   Aggregate=FALSE
                                   )
```

- Output **output_dataset** (note that P001 has two records for 2017 since she turns 18 on 25 March 2017 and therefore changes age band)

| person_id | timeframe | gender | ageband | persontime | persontime_outcome1 | outcome1 |
|-----------|-----------|--------|---------|------------|---------------------|----------|
| P001 | 2015 | F | 0-17 | 365 | 365 | 0 |
| P001 | 2016 | F | 0-17 | 366 | 366 | 0 |
| P001 | 2017 | F | 0-17 | 84 | 84 | 0 |
| P001 | 2017 | F | 18-44 | 281 | 281 | 0 |
| P001 | 2018 | F | 18-44 | 246 | 246 | 0 |
| P002 | 2015 | F | 18-44 | 49 | 49 | 0 |
| P002 | 2016 | F | 18-44 | 366 | 366 | 0 |
| P002 | 2017 | F | 18-44 | 365 | 177 | 1 |
| P002 | 2018 | F | 18-44 | 365 | 0 | 0 |
|P002 | 2019 | F | 18-44 | 365 | 0 | 0 |


## Other examples

See other examples in the code tab at [this link](https://github.com/IMI-ConcePTION/CountPersonTime/tree/main/examples/). To execute the examples, run the to_run.R script in each subfolder