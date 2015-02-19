The medical data model provides the building blocks for descriptions of medical conditions of patients, epidemiology and pathology of diseases as well as other diagnostic knowledge. It allows a clear description of human physiology, body functions, symptoms and all the meaningful relations between them.
It gives structure to patients medical data and is the basis for comparison and classification of different medical profiles. 


[![First draft of medical data model](images/medical-data-model.jpg)](images/medical-data-model.jpg)
> Note: The notation used shares some semantics with UML class diagrams

<a name="medical-concepts"></a>
##Medical Language
The medical language is the most fundamental part of the entire data model as it provides the system with all the parts and concepts necessary to represent descriptions of medical conditions, diseases, treatments and their manifold relations. It is a decomposition of medical knowledge and terminology into composable, descriptive units - the Medical Classifier. Any description of medical facts is created by composition of a set of medical classifiers.

|Entity|Description|Examples|
|:-----|:----------:|------:|
|Medical Classifier|Classifiers are the smallest unit for building descriptions of medical findings|-|
|Human physiology|A model of all concepts used to describe human physical structure and biochemical functions of cells, tissue, organs and other organic structures |-|
|Quantifiable| Any medical classifier that can be further described using quantifiers|-|
|Quantifier|Units of measurement quantify dimensions of medical classifiers|blood sugar(mmol/L)<br />pain intensity(5/10)<br />skin rash extension(20 cm²)| 

<a name="medical-profiles"></a>
##Medical Profiles

A medical profile, or personal health record, is what describes a persons medical history in terms of a chronology of medical findings. Any symptom, clinical test result, treatments, information about diet and family background contributes to the completeness of this profile.

|Entity|Description|Examples|
|:-----|:----------:|------:|
|Medical Finding|Description of any detectable medical fact about a patient -  a perceived symptom or result of clinical exam, laboratory measurement etc. Anything relevant to describe health situation of a patient. |-|
|Measurements|Many facts about the human body can be measured using laboratory tests or clinical examinations.| blood glucose level of X mmol/L <br /> antibody of streptococcus <br /> erythrocite sedimentation rate|
|Symptom|Many disfunctions and changes in health are directly perceivable [only] by the patient.|chronic hip pain <br /> severe regular headaches <br /> itching skin rash|
|Therapeutic Means|Any means to alleviate the symptoms or treat the causes of a disease|herbal medicine <br /> physical exercise <br /> diet <br /> drugs <br /> surgery|

<a name="archetype-profiles"></a>
### Archetype profiles
A medical condition can be characterized by the symptoms it causes and the way these symptoms develop over time. This is also referred to as the pathogenesis of the medical condition.
The purpose of archetype profiles is to capture the common variations of pathogenesis  - a blue print, identifying common cases of a specific diseases. Archetype profiles can be used to match real patient profiles in order to find information about possible causes for symptoms. Archetype profiles are defined and supervised by physicians.

<a name="patient-profiles"></a>
### Patient profiles
The majority of medical data will be real patient data, maintained by the patients themselves as their own personal health record. 

<a name="clustered-profiles"></a>
### Clustered profiles
Clustered profiles represent average cases extracted from groups of similar patients by machine learning algorithms. They extend the archetype profiles with more variations, eventually leading to the formation of more specific subclasses. 

<a name="medical-buddies"></a>
## Medical Peer Groups
OpenMed identifies people with similar medical conditions and establishes tracking relationships between them. This leads to the formation of groups of similar patients: people who are very likely to learn and benefit from each others progress.
 
The [recommender system](https://github.com/bennidi/OpenMed/wiki/recommender-system) will watch for important information added by the users and automatically distribute it to their peers. 

<a name="medical-diagnosis"></a>
##Medical Diagnosis
This part of the model can describe diseases in terms of signs which is the basis for the diagnostic procedure.

|Entity|Description|Examples|
|:-----|:----------:|------:|
|Syndrome|A syndrome is a collection of medical findings which if present in a specific case suggest the  presence of a certain disease.|-|
|Disease|[WIP]|-|


# Challenges

## Data collection
Large sets of real patient data is a prerequisite for the machine learning to function properly. The quality of clustered profiles depends on the size of the samples used to generate the profile.

Sources for patient profiles:
+ Patients themselves. Will take a while until patients submit quality data.
+ Digitize existing (paper based) patient profiles with groups of volunteers
  + designed as part of a course (additional seminar) in university of medicine
  + organized data collection camps
  + establishing helpdesks for patients to have their record digitized

Starting without patient profiles:
Archetype profiles can be defined based on existing literature (books of medical knowledge), (meta-)studies and databases

## Data quality
Data quality will be a primary issue in running an open medical information platform where everybody can enter data and as such has an influence on the functions working with that data. To protect against fraud or data corruption it should be ensured that
* a medical profile belongs to a real person and only one profile per person is available
* different methods of profile verification are available (sms, post ident, helpdesks)
* dynamic verification scores (secret) influence the profiles impact
* new, unverified profiles are not considered in clustering
* there is a continuous peer-review process of profiles and other parts of the model
* bots are be kept-out of the system
* automatic systems detect suspicious activity (secret)

Similar to the elaborate permission system used by the [stackexchange](http://stackexchange.com/) communities, a system of control is established using different roles that a community member can fulfil

Other factors that influence data quality: 
+ Mapping of natural language based descriptions with medical classifiers need to be accurate and intuitive
+  Excellent editor/wizard to guide anamnesis
+  Internationalization and handling of synonyms as well as ambiguous terms
+ Striving towards complete profiles
+ Flexible data model that can evolve with growing data and requirements
