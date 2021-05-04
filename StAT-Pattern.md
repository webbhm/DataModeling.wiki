StAT (Standard Activity Template) was the name given to this design by a project manager at Monsanto.  This is a template pattern that is customized for individual projects, but serves as a 'common core' that gives data interoperability.  The component names came from standard BPM notation.

You will also find similarities with Data Warehouse star modeling.  All of these sources see the 'heart' of the model being an activity (something associated with a date).  Associated with this date (When) are the:

* Who
* What
* Where
* Status

* Who is the [participant](https://github.com/DataModeling/blog/wiki/Data-Model:-Participant) and/or the [subject](https://github.com/DataModeling/blog/wiki/Data-Model:-Subject).  The participant is the person or thing performing the event (ie. taking a measurement), and the subject is what they are measuring.
* What is the name of the activity being performed, the workflow step
* Where is the location of the activity.  This may be a latitude and longitude, or the id of a plant, petri dish or machine.
* Status has three parts.  There is an overall summary status (In Process, Success, Failure, Canceled), and a custom qualifier (why it failed).  An optional comment is also a part of the status.
## Main Entities
The main fields of the StAT pattern are:
* [Activity Types](https://github.com/webbhm/DataModeling/wiki/Data-Model:-Activity-Type)
* [Subject](https://github.com/webbhm/DataModeling/wiki/Data-Model:-Subject)
* [Attribute](https://github.com/webbhm/DataModeling/wiki/Data-Model:-Attribute)
* [Value](https://github.com/webbhm/DataModeling/wiki/Data-Model:-Attribute-Value)
* [Units](https://github.com/webbhm/DataModeling/wiki/Data-Model:-Attribute-Value)
* [Participant](https://github.com/webbhm/DataModeling/wiki/Data-Model:-Participant)
* [Location](https://github.com/webbhm/DataModeling/wiki/Data-Model:-Location)
* [Status](https://github.com/webbhm/DataModeling/wiki/Data-Model:-Status)
* [Protocol](https://github.com/webbhm/DataModeling/wiki/Data-Model:-Protocol) (Recipe)

## Activity Type
A business process model is normally used to identify the activities.  Each process step is an activity.
For citizen science and small projects there often is not a business model, and the only "process" is an observation - the recording of a temperature or some other environmental factor.

## Detail Relational Data Models

## Environment Observation Data Model
Environmental observations are measurements about the environment, the context of the plants: temperature, humidity, lights, etc.  These are captured by the participant, which is usually a sensor, but may be done by a person.
Environmental observations in a controlled environment are boring.  They are only used to confirm that the perscription/plan was followed, that the thermostat kept the temperature where it was suppose to be.
In a natural setting, Environment Observations are usually the main concern and focus of research.
![Phenotype Observation](https://github.com/futureag/blog/blob/master/static/images/Environment_Observation.png)
## Phenotype Observation Data Model
In plant studies, phenotype observations are critical.
These are measurements about the plant, or parts of the plant.  These include height, weight, color, flavor and health.   Normally these are recorded by a person, but could be derived from camera images.
![Phenotype Observation](https://github.com/futureag/blog/blob/master/static/images/Phenotype_Observation.png)
Location becomes tricky.  Simple observations are of a plant, using a plant id or possibly a pot id.  The difficulty comes when the observation is made on a sub-part of the plant (third leaf from the bottom, second fruit harvested).

## Participant
![Participant](https://github.com/DataModeling/blog/blob/master/static/images/Participant.png)
## Administrative
![Administrative](https://github.com/futureag/blog/blob/master/static/images/Admin.png)

## Agronomic Activity Data Model
These are the events of planting seeds, treatments (adding water, fertilizer, etc) and harvesting.

## Issues
* [Mass Objects](https://github.com/futureag/blog/wiki/Data-Model:-Mass-Objects)
* [Derived Data](https://github.com/futureag/blog/wiki/Data-Model:-Derived-Data)
* [Compound Terms](https://github.com/futureag/blog/wiki/Data-Model:-Compound-Terms)
* [Parts](https://github.com/futureag/blog/wiki/Data-Model:-Plant-parts-and-sub-parts)