Medium is not only a technical software platform, it is a project to coordinate the collaboration of many people with different skills and backgrounds on a pool of open data. A major aspect of the project is of course the technical design and development of the software and data models that will be used to store and retrieve data and the algorithms and tools to analyse that data.

But smart technology alone will not solve the problem of providing medical advice. As important as the right technology is a healthy community process that allows people to take different roles (patients, general doctors, neurologists, programmers...), providing distinct types of information and supervising different parts of the system.

Furthermore, the available medical knowledge needs to continuously evolve and improve in quality. It is very unlikely that all the models, algorithms and other parts of the system will work correctly and produce the expected results right from the beginning. Instead of trying to create a perfect system from scratch it is much more promising to build the possibility for evolution into its core. People need to be able to interact with it in order to add new information and adjust existing knowledge. Only if the system can learn from people may it be able to teach them.

Medium helps patients to manage their own [personal health record](Glossary#phr) and anonymously share it with the rest of the online community. 
Their individual collection of medical data is guided by models of medical expertise (developed mainly by physicians) and the knowledge gained from profiles of other patients. Each medical record is managed by its owner but consists of precise descriptions using medical terminology.
Machine learning algorithms compare and categorize people's medical records to find groups of related patients and extract knowledge from similar descriptions of medical problems or solutions.

 Patients can use this information to actively search for other patients with similar profiles to learn from their experience and share their own knowledge. An automated recommendation system uses this information to identify relative progress made by individuals and selectively distribute relevant knowledge to users with matching profiles. Thus, patients with similar [medical profiles](Medical-Profiles) automatically receive updates about the progress made by their [peers](Medical-Profiles#medical-buddies) such that individual discoveries quickly spread through the network.  

The collected medical profiles will also be used to compile *statistical medical knowledge*. These statistics are meant to guide users when assessing effectiveness of treatments, as well as alert them to potential risks, such as experienced side-effects or surgery complications.

Users of Medium can run interactive searches on a collection of symptoms to receive statistical information on related medical conditions and recommendations for possibly relevant clinical tests or potentially useful therapeutic means. It is also possible to save specific search requests in order to receive updated results as soon as other users add new information.

Medium aims to include and promote approaches of alternative medicine as well as any other method that people invent for themselves as long as there is evidence for its effectiveness among the user base.

## The technical aspect
The two major features of Medium are the *promotion of progress made by individual patients* to the network of similar patients and the *generation of suggestions* about possible causes and treatment of symptoms. To accomplish these two tasks Medium draws upon two distinct sources of information. 

(1) Explicit [models of medical knowledge](Medical-Data-Model) provide facts about human physiology, [medical conditions](http://en.wikipedia.org/wiki/Disease) and their [etiology](http://en.wikipedia.org/wiki/Etiology_%28medicine%29), symptoms and [signs](http://en.wikipedia.org/wiki/Medical_sign) of diseases, diagnostic examinations etc. They are a representation of the standard medical knowledge (taught to students of medicine and applied by doctors in their everyday work). These models are created, supervised and evolved by teams of physicians.

(2) Another form of medical knowledge is represented by [medical profiles](Medical-Profiles) - the individual cases of a disease as examples of how a medical condition emerges and develops. The entire set of profiles constitutes a rich pool of medical knowledge that can be analyzed algorithmically to find groups and subgroups of related profiles. There are different types of profiles collaboratively created and maintained by patients as well as physicians:
* [archetype profiles](Medical-Profiles#archetype-profiles) represent typical cases of medical conditions (as found in the books) and are defined and supervised by physicians
* [patient's medical records](Medical-Profiles#patient-profiles) represent the individual cases of real people and are maintained by their owners 
* [clustered profiles](Medical-Profiles#clustered-profiles) represent average cases extracted from groups of similar patients by machine learning algorithms


The type of information that can be identified using profile analysis are suggestions about *(a) potential causes* for a medical condition *(b) medical examinations* to be taken to fill in missing pieces of information *(c) treatment options* and their empirical effectiveness.

In order to extract this information from a given set of medical records the algorithms need an understanding of what two distinct records have in common. In other words, they need knowledge about how to calculate the similarity between the different features of those records. This knowledge exists in the form of distance metrics. Distance metrics are the foundation for the automated formation of groups and subgroups of related medical profiles. Clever definition and continuous refinement of different kinds of distance metrics is a key success factor. [WIP]

(a) Identifying potential causes of a medical condition

To find potential diagnoses for a new medical record, only profiles with an established diagnosis are included in the comparison process and resulting set of matches. Depending on the set of matches there are multiple scenarios.

The best possible scenario is to have a 100% match with an archetype profile and all other high ranking matches with individual patient or clustered profiles sharing the same diagnosis as represented by the archetype profile. This is the strongest indication for the causes of a medical condition that one might get.

Another more likely scenario, is to have multiple high ranking matches sharing the same diagnosis and contra-indicating matches scoring very low.

Another scenario is to have multiple matches with different diagnosis that rank almost equally. In that situation it might be possible for the system to determine what kind of additional information is needed to get more specific matches. The system might suggest diagnostic tests that could help to narrow down the set of matches (differential diagnostics) or require the patient to enter more data.

(b) Suggestions about medical examinations
It is common that a set of symptoms is not sufficiently specific to identify their cause with satisfying certainty. In a process called [differential diagnosis](Glossary#diagnosis) different medical examinations and tests are used to narrow down the set of potential causes. Each test results in a new medical fact about the patient such that the description of her/his case increases in specificity. Suggestions about useful medical examinations can be extracted from the medical data models as well as from archetype and clustered medical profiles.


(c) Finding treatment options

With or without diagnosis, there are always measures available to improve a patient's well being - changes in diet, exercise and physiotherapy, pharmaceuticals or herbal medicine or even surgery. All of those are meant to alleviate or cure a persons symptoms. The choice between available treatments should be made according to evidence on their efficacy and risks. Overall treatments efficiency is measured as the average efficiency of all patients who have tried and rated the treatment. More specific treatment efficacy can be calculated for individual subgroups that have more in common with a particular case than the average of all patients. 

## The community process
* different roles and rights depending on level of expertise

## Interactivity

* excellent guidance when collecting information on individual cases ([anamnesis](http://en.wikipedia.org/wiki/Medical_history)). depending on the data entered by the user (medical context), the system will identify probably missing information or other ways to improve the profile
* clustered profiles discovered by the system will are peer reviewed by physicians
* users will have the possibility to provide feedback about the usefulness of the systems suggestions