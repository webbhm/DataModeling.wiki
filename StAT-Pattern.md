You will also find similarities with Data Warehouse star modeling.  All of these sources see the 'heart' of the model being an activity (something associated with a date).  Associated with this date are the:
* 'who'
* 'what
* 'where'
* 'when' (the data)
*  status

* Who is the participant](https://github.com/futureag/blog/wiki/Data-Model:-Participant) and/or the [subject](https://github.com/futureag/blog/wiki/Data-Model:-Subject).  The participant is the person or thing performing the event (taking a measurement), and the subject is what they are measuring.
* What covers the type of activity being performed.
* Where is the location of the activity
* Status indicated if the activity finished successfully, failed, or was canceled.  Status often has more detailed parts such as a qualifier (why it failed), and optionally comments.

## Main Entities
* [Activity Types](https://github.com/futureag/blog/wiki/Data-Model:-Activity-Type)
* [Subject](https://github.com/futureag/blog/wiki/Data-Model:-Subject)
* [Attribute](https://github.com/futureag/blog/wiki/Data-Model:-Attribute)
* [Value](https://github.com/futureag/blog/wiki/Data-Model:-Value)
* [Units](https://github.com/futureag/blog/wiki/Data-Model:-Attribute-Value)
* [Participant](https://github.com/futureag/blog/wiki/Data-Model:-Participant)
* [Location](https://github.com/futureag/blog/wiki/Data-Model:-Location)
* [Status](https://github.com/futureag/blog/wiki/Data-Model:-Status)
* [Protocol](https://github.com/futureag/blog/wiki/Data-Model:-Protocol) (Recipe)

## Environment Observation Data Model
Environmental observations are measurements about the environment, the context of the plants: temperature, humidity, lights, etc.  These are captured by the participant, which is usually a sensor, but may be done by a person.
![Phenotype Observation](https://github.com/futureag/blog/blob/master/static/images/Environment_Observation.png)
## Phenotype Observation Data Model
These are measurements about the plant, or parts of the plant.  These include height, weight, color, flavor and health.   Normally these are recorded by a person, but could be derived from camera images.
![Phenotype Observation](https://github.com/futureag/blog/blob/master/static/images/Phenotype_Observation.png)

## Participant
![Participant](https://github.com/futureag/blog/blob/master/static/images/Participant.png)
## Administrative
![Administrative](https://github.com/futureag/blog/blob/master/static/images/Admin.png)

## Agronomic Activity Data Model
These are the events of planting seeds, treatments (adding water, fertilizer, etc) and harvesting.

## Issues
* [Mass Objects](https://github.com/futureag/blog/wiki/Data-Model:-Mass-Objects)
* [Derived Data](https://github.com/futureag/blog/wiki/Data-Model:-Derived-Data)
* [Compound Terms](https://github.com/futureag/blog/wiki/Data-Model:-Compound-Terms)
* [Parts](https://github.com/futureag/blog/wiki/Data-Model:-Plant-parts-and-sub-parts)