# A place to talk about TimeManager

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