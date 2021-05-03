My career in data modeling has spanned disciplines from aerospace (McDonnell-Douglas Aircraft), finance (A.G. Edwards brokerage), genomics and agriculture (Monsanto Corporation).  Most of my time was with relational databases (Oracle), but I have also been involved with data warehouse design and No-SQL databases (Hadoop and Couch).  I have very much enjoyed branching off into Ontology and related subjects.

The biggest influence on my thinking was a project to study efficacy across an entire research pipeline from discovery of new genetic material, through genomics and cloning, to field trials and production. This involved cleaning up data from disparate legacy systems into a standard format that supported a range of analytics and discovery.  This was done in a productive collaboration with a group which was using Business Process Modeling for developing new systems.



## Design and Patterns
Besides the traditional discipline of relational data modeling (Normalizing), the two big influences on my design philosophy have been [Peter Coad](https://github.com/webbhm/DataModeling/wiki/Peter-Coad)'s modeling patterns, and insights from [Business Process Modeling](https://github.com/webbhm/DataModeling/wiki/Business-Process-Modeling).  You will also find similarities with Data Warehouse star modeling.  All of these sources see the 'heart' of the model being an activity (something associated with a data).  Associated with this data are the 'who', 'what', 'where', 'when' (the date) and status of the activity.
* Who is the [participant](https://github.com/webbhm/DataModeling/wiki/Data-Model:-Participant) and/or the [subject](https://github.com/webbhm/DataModeling/wiki/Data-Model:-Subject).  The participant is the person or thing performing the event (sensor taking a measurement), and the subject is what they are measuring (air, water, plant, etc.).
* What crs the toveype of activity being performed.
* Where is the location of the activity
* Status indicates if the activity finished successfully, failed, or was canceled.  Status often has more detailed parts such as a qualifier (why it failed), and optionally comments.