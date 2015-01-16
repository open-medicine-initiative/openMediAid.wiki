OpenMed wants to help people to take better medical decisions by providing them with case-specific medical information. In order to do this, a concise and medically sound description of the case - also referred to as _[medical profiles](Medical-Profiles)_ - must be fed into the system. This description is created by the user her/himself using an interactive editor with text fields, drop-downs, drag & drop lists etc.

However, an entry in a medical profile is not simply a piece of text but a combination of known medical concepts. In other words, what appears to be a textual description of a medical condition actually maps into a well-formed data model that allows aggregation and comparison with other users profiles.

A detailed description of the core data model is presented in the page [Medical Data Model](Medical-Data-Model).

## The technical aspect
The two major features of OpenMed are the *automatic distribution of useful knowledge* within the networks of medical peers and the *generation of statistics* about possible causes and treatment of symptoms. To accomplish these two tasks OpenMed draws upon two distinct sources of information. 

(1) Explicit [models of medical knowledge](Medical-Data-Model) provide facts about human physiology, [etiology](http://en.wikipedia.org/wiki/Etiology_%28medicine%29), symptoms and [signs](http://en.wikipedia.org/wiki/Medical_sign) of diseases, clinical tests and all sorts of treatments. They are a representation of the common medical knowledge - as applied by doctors in their everyday work. These models are created, supervised and evolved by teams of physicians.

(2) Another form of medical knowledge is represented by [medical profiles](Medical-Profiles) - the individual cases of a disease as examples of how a medical condition emerges and develops. The entire set of profiles constitutes a rich pool of medical knowledge that can be analyzed algorithmically to find groups and subgroups of related profiles. There are different types of profiles collaboratively created and maintained by patients as well as physicians:
* [archetype profiles](Medical-Profiles#archetype-profiles) represent typical cases of medical conditions (as found in the books) and are defined and supervised by physicians
* [patient's medical records](Medical-Profiles#patient-profiles) represent the individual cases of real people and are maintained by their owners 
* [clustered profiles](Medical-Profiles#clustered-profiles) represent average cases extracted from groups of similar patients by machine learning algorithms


For a given profile, the information that can be extracted using profile comparison are statistics about *(a) potential causes* for a medical condition *(b) medical examinations* to be taken to fill in missing pieces of information *(c) treatment options* and related statistics of benefits & risks.

In order to extract this information from a given set of medical records the algorithms need an understanding of what two distinct records have in common. In other words, they need knowledge about how to calculate the similarity between the different features of those records. This knowledge exists in the form of distance metrics. Distance metrics are the foundation for the automated formation of groups and subgroups of related medical profiles. Clever definition and continuous refinement of different kinds of distance metrics is a key success factor. [WIP]

(a) Identifying potential causes of a medical condition

To find potential diagnoses for a new medical record, only profiles with an established diagnosis are included in the comparison process and resulting set of matches. Depending on the set of matches there are multiple scenarios.

The best possible scenario is to have a 100% match with an archetype profile and all other high ranking matches with individual patient or clustered profiles agreeing.  
Another more likely scenario, is to have multiple high ranking matches sharing the same diagnosis and contra-indicating matches scoring very low.  
Another scenario is to have multiple matches with different diagnosis that rank almost equally. In that situation it might be possible for the system to determine what kind of additional information is needed to get more specific matches.

(b) Suggestions about medical examinations
It is common that a set of symptoms is not sufficiently specific to identify their cause with satisfying certainty. In a process called [differential diagnosis](Glossary#diagnosis) different medical examinations and tests are used to narrow down the set of potential causes. Each test results in a new medical fact about the patient such that the description of her/his case increases in specificity. Suggestions about useful medical examinations can be extracted from the medical data models as well as from archetype and clustered medical profiles.


(c) Finding treatment options

With or without diagnosis, there are always measures available to improve a patient's well being - changes in diet, exercise and physiotherapy, pharmaceuticals or herbal medicine. All of those are meant to alleviate or cure a person's symptoms. The choice between available treatments should be made according to evidence on their benefits and risks. Overall treatment benefit is measured as the average benefit of all patients who have tried and rated the treatment. More specific treatment benefit can be calculated for individual subgroups that have more in common with a particular case than the average of all patients (medical peers). 

## The community process
Smart technology alone will not solve the problem of providing medical advice. As important as the right technology is a healthy community process that allows people to participate in different roles - patients, general doctors, neurologists, software engineers etc. - providing distinct types of information and supervising different parts of the system.

Information exchange and collaboration must be transparent such that everybody can get involved and understand how decisions have made. A community moderation system based on trust and reputation inspired by [stackexchange.com](http://blog.stackoverflow.com/2009/05/a-theory-of-moderation/) and wikipedia.org will help coordinate the efforts of larger groups of people.

## Interactivity
The available medical knowledge needs to continuously evolve and improve in quality. It is very unlikely that all the models, algorithms and other parts of the system will produce the expected results right from the beginning. Instead of trying to create a perfect system from scratch it is much more promising to build the possibility for evolution into its core. People need to be able to interact with it in order to add new information and adjust existing knowledge. Only if the system can learn from people may it be able to teach them.

* excellent guidance when collecting information on individual cases ([anamnesis](http://en.wikipedia.org/wiki/Medical_history)). depending on the data entered by the user (medical context), the system will identify probably missing information or other ways to improve the profile
* clustered profiles discovered by the system will are peer reviewed by physicians
* users will have the possibility to provide feedback about the usefulness of the systems suggestions
[WIP]