Descriptions of medical concepts may very from person to person (even among experts) and are different depending on language and level of expertise. To rule out those inconsistencies in medical descriptions and to make medical profiles comparable across language and cultural borders a single representation of knowledge is necessary.

The medical data model provides this building block for descriptions of medical conditions of patients, epidemiology and pathology of diseases as well as other diagnostic knowledge. It is a formalization of the medical domain that allows containing description of human physiology, body functions, symptoms and all the meaningful relations between them.

It is used to give structure to patients medical data and is the basis for comparison and classification of different medical profiles. 

[![First draft of medical data model](images/medical-data-model.jpg)](images/medical-data-model.jpg)
> Note: The notation used shares some semantics with UML class diagrams

<a name="medical-language"></a>
##Medical Language
The medical language is the most fundamental part of the entire data model as it provides the system with all the parts and concepts necessary to represent descriptions of medical conditions, diseases, treatments and their manifold relations. It is a decomposition of medical knowledge and terminology into composable, descriptive units - the Medical Classifier. Any description of medical facts is created by composition of a set of medical classifiers.

|Entity|Description|Examples|
|:-----|:----------:|------:|
|Medical Classifier|Classifiers are the smallest unit for building descriptions of medical findings|-|
|Human physiology|A model of all concepts used to describe human physical structure and biochemical functions of cells, tissue, organs and other organic structures |-|
|Quantifiable| Any medical classifier that can be further described using quantifiers|-|
|Quantifier|Units of measurement quantify dimensions of medical classifiers|blood sugar(mmol/L)<br />pain intensity(5/10)<br />skin rash extension(20 cm²)| 


<a name="medical-profiles"></a>
Medical Profiles

|Entity|Description|Examples|
|:-----|:----------:|------:|
|Medical Finding|Description of any detectable medical fact about a patient -  a perceived symptom or result of clinical exam, laboratory measurement etc. Anything relevant to describe health situation of a patient. |-|
|Measurements|Many facts about the human body can be measured using laboratory tests or clinical examinations.| blood glucose level of X mmol/L <br /> antibody of streptococcus <br /> erythrocite sedimentation rate|
|Symptom|Many dysfunctions and changes in health are directly perceivable [only] by the patient.|chronic hip pain <br /> severe regular headaches <br /> itching skin rash|
|Therapeutic Means|Any means to alleviate the symptoms or treat the causes of a disease|herbal medicine <br /> physical exercise <br /> diet <br /> drugs <br /> surgery|

<a name="medical-diagnosis"></a>
##Medical Diagnosis
This part of the model can describe diseases in terms of signs which is the basis for the diagnostic procedure.

|Entity|Description|Examples|
|:-----|:----------:|------:|
|Syndrome|A syndrome is a collection of medical findings which if present in a specific case suggest the  presence of a certain disease.|-|
|Disease|[WIP]|-|
