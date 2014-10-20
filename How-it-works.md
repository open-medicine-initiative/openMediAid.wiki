The two major features of Medium are the *promotion of progress made by individual patients* to the network of similar patients and the *generation of suggestions* about possible causes and treatment of symptoms. To accomplish these two tasks Medium draws upon two distinct sources of information. 

(1) Explicit [models of medical knowledge](Medical-Data-Model) provide facts about human physiology, medical conditions and their [etiology](http://en.wikipedia.org/wiki/Etiology_%28medicine%29), symptoms and signs of diseases, diagnostic examinations etc. They are a representation of the standard medical knowledge taught to students of medicine when they are on the way to become a doctor. These models are created, supervised and evolved by teams of medical experts.

(2) Another form of medical knowledge is represented by [medical profiles](Medical-Profiles), the individual cases of a disease as examples of how a medical condition emerges and develops. The entire set of profiles constitutes a rich pool of medical knowledge that can be analyzed algorithmically to find groups and subgroups of related profiles. There are different types of profiles collaboratively created and maintained by patients as well as medical experts:
* [archetype profiles](Medical-Profiles#archetype-profiles) represent typical cases of medical conditions (as found in the books) and are defined and supervised by medical experts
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

# Interactivity
[WIP]