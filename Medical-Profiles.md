A medical profile, or personal health record, is what describes a persons medical history in terms of a chronology of medical facts. Any symptom, clinical test result, treatment and procedure, information about diet contributes to the richness of this profile.

| Type | Description | Examples |
| ------------- |:-------------:|:-----:|
|Symptoms|The identifiable signs that point a medical condition|high blood pressure, joint swelling, skin rash|
|Clinical tests|The results of diagnostic procedures|X-Ray, insulin levels |
|Treatments|Measures taken to treat symptoms or causes of a medical condition|medication intake, physiotherapy, yoga, diet change, nutrition supplements, surgery|

# The data pool
The full set of medical profiles contributed and maintained by the community constitutes a pool of medical data that is one of the primary sources for OpenMed's inference of medical knowledge. There will be at least the following classes of medical profiles.

<a name="archetype-profiles"></a>
## Archetype profiles
A medical condition can be characterized by the symptoms it causes and the way these symptoms develop over time. This is also referred to as the pathogenesis of the medical condition.
The purpose of archetype profiles is to capture the common variations of pathogenesis  - a blue print, identifying common cases of a specific diseases. Archetype profiles can be used to match real patient profiles in order to find information about possible causes for symptoms. Archetype profiles are defined and supervised by physicians.

<a name="patient-profiles"></a>
## Patient's medical profiles
The majority of medical data will be real patient data, maintained by the patients themselves as their own personal health record. 

<a name="clustered-profiles"></a>
## Clustered profiles
Clustered profiles represent average cases extracted from groups of similar patients by machine learning algorithms. They extend the archetype profiles with more variations, eventually leading to the formation of more specific subclasses. 

<a name="medical-buddies"></a>
## Medical Buddies
OpenMed identifies people with similar medical conditions and establishes tracking relationships between them. This leads to the formation of groups of similar patients, called *medical buddies*: people who are very likely to learn and benefit from each others progress.
 
A [recommender system](https://github.com/bennidi/OpenMed/wiki/recommender-system) will watch for important information added by users and automatically distribute those in form of recommendations. 


# Data quality
Data quality will be a primary issue in running an open medical information platform where everybody can enter data and as such has an influence on the functions working with that data. To protect against fraud or data corruption it should be ensured that
* a medical profile belongs to a real person and only one profile per person is available
* there is a continuous peer-review process
 Similar to the elaborate permission system used by the [stackexchange](http://stackexchange.com/) communities, a system of control is established using different roles that a community member can fulfil
* bots are be kept-out of the system
* Meta annotations for profiles

Other factors that influence data quality: 
+ Excellent guidance for data input process
+ Striving towards complete profiles
+ Flexible data model that can evolve with growing data and requirements

