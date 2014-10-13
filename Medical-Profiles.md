A medical profile is what describes the medical story of a single patient. It contains information on symptoms, clinical test results, therapy (see #5 ) etc. Traditionally, the medical record is managed by doctors and corresponding medical institutions. Hence, the data is not easily accessible and many times not available for structured/algorithmic analysis.

# The data pool
## archetype profiles
representing typical cases of medical conditions defined and supervised by <a name="clinicians"></a>clinicians
+ primary use case: blue print, identifying common cases of a specific disease. no information on treatment, medication etc. Only meant for diagnostic proposals
+ transparent use: marked and treated as such -> can be seen by anyone, will be highlighted in searches
+ collaboration: everybody can annotate and discuss
## patient's medical records
maintained by their <a name="patients"></a>owners and 
## clustered profiles
representing average cases extracted from groups of similar patients by machine learning algorithms 
+ the basis for the recommender system

## Medical Buddies
Medium identifies people with similar medical conditions and establishes tracking relationships between them. This leads to the formation of groups of similar patients, called *medical buddies*<a name="medical-buddies"></a>: people who are very likely to learn and benefit from each others progress.
 
 A [recommender system](https://github.com/bennidi/medium/wiki/recommender-system) will watch for important information added by users and automatically distribute those in form of recommendations. 


# Data quality
Data quality will be a primary issue in running an open medical information platform where everybody can enter data and as such has an influence on the functions working with that data. To protect against fraud or data corruption it should be ensured that
* a medical profile belongs to a real person and only one profile per person is available
* there is a continuous review process
 Similar to the intricate rights system used by stackoverflow.com, a system of control is established using different roles that a community member can fulfil
* bots are be kept-out of the system
* Meta annotations for profiles

Other factors that influence data quality: 
+ Excellent guidance for data input process
+ Striving towards complete profiles
+ Flexible data model that can evolve with growing data and requirements

