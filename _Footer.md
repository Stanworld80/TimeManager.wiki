# A place to talk about TimeManager

MVP 002 

suggestion of news features : 

- autocompletion of the activity selection in the MainActivity , based on the list of existing activities in the Database

- ringer : a ability to ring a sound every X seconds on the CurrentActivity , can be turned on/off ,the X is set by the user , and saved as preferences for each activity in the database (so adding a new column "ringerPeriod"

- statistic by week / by month / by year  , and % of times 

- possibility of adding "new" passed instances 

- possibility of modifying passed instances

- ArtificialInteliggence for descicion helpers

- Interaction with Google Agenda ?






MVP 001 :
a model of data

2 tables: 
activities  
instances

## Activities

* _id
* name


## Instances

* _id
* activityId
* startTime
* endTime

## Pauses

* _id
* instanceId
* startPauseTime
* endPauseTime

In the first MVP(Minimal viable product) we will ignore the Pause 
 
**27:04:2019** - #**TODO** : When press the button 'Terminate', the chronometer  stop and the data must be saved in the database Intances table.

**18:06:2019**___ah the bug was about the Pause ;-), okay then