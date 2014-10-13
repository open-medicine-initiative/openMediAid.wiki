A medical profile is what describes the medical story of a single patient in terms of a chronology of medical events.

| Type | Description | Examples |
| ------------- |:-------------:|:-----:|
|Symptoms|The identifiable signs that indicate a medical condition|high blood pressure, joint swelling, skin rash|
|Clinical tests|The results of diagnostic procedures|X-Ray, insulin levels |
|Treatments|Measures taken to treat symptoms or causes of a medical condition|medication intake, physiotherapy, yoga, diet change, nutrition supplements, surgery|

# The data pool

<a name="clinicians"></a><a name="archetype-profiles"></a>
## Archetype profiles
A medical condition can be characterized by the symptoms it causes and the way these symptoms develop over time. This is also referred to as the pathogenesis of the medical condition.
The purpose of archetype profiles is to capture the common variations of pathogenesis  - a blue print, identifying common cases of a specific diseases. They are used to generate suggestions about possible diagnosis.
Archetype profiles are defined and supervised by  medical experts.

<a name="patients"></a><a name="patient-profiles"></a>
## Patient's medical profiles
The majority of medical data will be real patient data, submitted by the users of the platform. 

<a name="clustered-profiles"></a>
## Clustered profiles
Clustered profiles represent average cases extracted from groups of similar patients by machine learning algorithms. They extend the archetype profiles with more variations.

<a name="medical-buddies"></a>
## Medical Buddies
Medium identifies people with similar medical conditions and establishes tracking relationships between them. This leads to the formation of groups of similar patients, called *medical buddies*: people who are very likely to learn and benefit from each others progress.
 
A [recommender system](https://github.com/bennidi/medium/wiki/recommender-system) will watch for important information added by users and automatically distribute those in form of recommendations. 


# Data quality
Data quality will be a primary issue in running an open medical information platform where everybody can enter data and as such has an influence on the functions working with that data. To protect against fraud or data corruption it should be ensured that
* a medical profile belongs to a real person and only one profile per person is available
* there is a continuous review process
 Similar to the intricate permission system used by stackoverflow.com, a system of control is established using different roles that a community member can fulfil
* bots are be kept-out of the system
* Meta annotations for profiles

Other factors that influence data quality: 
+ Excellent guidance for data input process
+ Striving towards complete profiles
+ Flexible data model that can evolve with growing data and requirements

