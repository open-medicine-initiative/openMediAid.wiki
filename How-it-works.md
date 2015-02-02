OpenMed wants to help people take better medical decisions by providing them with case-specific medical information. This is done in a three-steps process that takes a description of a [medical case](Medical-Data-Model#medical-profile) as its input.

*1. Case description*<br />
The knowledge discovery process starts with a description of the medical case for which relevant information is to be found. The creation of that description depends on a database of medical knowledge and an editor to provide guidance in this process.  
*2. Profile matching*<br />
This step matches the source profile (=> medical case) against a database of existing profiles in order to collect all profiles relevant to the case.  
*3. Profile exploration*<br />
The matching profiles retrieved from the database contain information that is not present in the source profile, i.e. links to diseases, established treatments, statistics about treatments used by other patients, additional clinical evidence that is missing in the source profile.

## Medical knowledge 
All of the available medical knowledge is built from three major types of medical information all combined in one large interrelated model.

*(1) [Medical Concepts](Medical-Data-Model#medical-concepts)*<br />
The foundation for any description of medical facts is a model of the core concepts of medicine like human physiology (anatomy, biochemistry), basic symptoms, measurables (antibody, blood sugar...). These models are created, supervised and evolved by teams of physicians.

*(2) [Medical Profiles](Medical-Data-Model#medical-profiles)*<br />
A medical profile is a description of a medical case formulated in terms of the concepts provided by the framework of medical language. Each case is an example of how a syndrome or disease emerges and develops, optionally including environmental factors, history of treatment and family background. There are different types of profiles collaboratively created and maintained by patients as well as physicians:
* [archetype profiles](Medical-Data-Model#archetype-profiles) represent typical cases of medical conditions (as found in the books) and are defined and supervised by physicians
* [patient profiles](Medical-Data-Model#patient-profiles) represent the individual cases of real patients and are maintained by their owners 
* [clustered profiles](Medical-Data-Model#clustered-profiles) represent average cases built from groups of similar patients by machine learning algorithms

*(3) [Medical Relations](Medical-Data-Model#medical-relations)*<br />
A significant part of medical knowledge exists as relations between concepts, i.e. relations connect one specific concepts with another. For example, a description of a set of symptoms is associated with a disease, a specific symptom might frequently occur as a secondary symptom of another, a specific treatment is used to treat a symptom or cure a disease.

## Profile matching
Profile matching is the process of finding related profiles for a given description of a medical case. It is based on a framework of distance metrics and a scoring model to rank matching results. The matching algorithm takes two profiles and a set of distance metrics to compute a set of characteristic values used to rank the profiles similarity.

### Distance Metrics
The problem of measuring how much two profiles have in common can be decomposed into smaller computations of similarity based on the medical findings that make up each profile. This can be achieved with a function (distance metric) that takes two medical findings as its input and produces a real number describing their similarity. Applying a set of distance metrics to a pair of medical profiles will result in a set of aggregated values that describe the profiles overall similarity. A library of parametrizable distance metrics can be built over time and used to compose specialized notions of similarity. 
[WIP]

### Scoring Model
Distance metrics are used to produce sets of numbers as a representation of the profiles' similarity. A scoring model is used to associate each number with a weight in order to produce a more case specific notion of similarity.
[WIP]

## Profile exploration

*Evaluating treatment options*<br />
[WIP]

*Supporting differential diagnosis*<br />
It is common that a set of symptoms is not sufficiently specific to identify their cause with satisfying certainty. In a process called [differential diagnosis](Glossary#diagnosis) different medical examinations and tests are used to narrow down the set of potential causes. Each test results in a new medical fact about the patient such that the description of her/his case increases in specificity.

<a name="anamnesis"></a>
## Anamnesis
A concise, unambiguous and medically sound description of a medical case is constructed in terms of established medical terminology in a process called [anamnesis](http://en.wikipedia.org/wiki/Medical_history). The description is created with an interactive editor that can be used by non-experts to describe their condition. The editor provides guidance in the data collection process and helps to map textual descriptions into the underlying data model.

Providing excellent guidance during the anamnestic process is essential for the correct functioning of the profile matching. Flawed descriptions of medical cases can not produce reliable matches with other profiles and can generate misleading information. 

## Supervision and Evolution
The available medical knowledge needs to continuously evolve and improve in quality. It is very unlikely that all the models, algorithms and other parts of the system will produce the expected results right from the beginning. Instead of trying to create a perfect system from scratch it is much more promising to build the possibility for evolution into its core. People need to be able to interact with it in order to add new information and adjust existing knowledge. Only if the system can learn from people may it be able to teach them.

Smart technology alone will not solve the problem of providing medical advice. As important as the right technology is a healthy community process that allows people to participate in different roles - patients, general doctors, neurologists, software engineers etc. - providing distinct types of information and supervising different parts of the system.

Information exchange and collaboration must be transparent such that everybody can get involved and understand how decisions have made. A community moderation system based on trust and reputation inspired by [stackexchange.com](http://blog.stackoverflow.com/2009/05/a-theory-of-moderation/) and wikipedia.org will help coordinate the efforts of larger groups of people.
