## Finding potential diagnosis
People with unexplained health problems are interested in all pieces of information that could help them to find a correct diagnosis. They can use Medium to find other people with similar issues who have an accepted diagnosis for their condition. They can inform themselves about relevant clinical tests as well as medical specialists to consult.

## Finding effective treatment
People with certain medical conditions are interested in all possible options that can be explored to improve their situation. They can use Medium to find out about people with the same diagnosis and get statistical information about what kind of treatment they use and how effective it is. They can expand their own options by discovering what other patients like them have tried to treat their symptoms. And people are way more creative than just taking pills and relying on services provided by the public health system.

## Expert exchange
Clinicians are interested in the experiences and expertise of their colleagues as well as statistical information about different groups of patients. They can use Medium to browse medical stories of interesting patients and create virtual patient profiles to make use of the recommender system.

# Inside the machine
Medium works by comparing medical profiles of patients in order to identify helpful information and make that information accessible to the appropriate recipients. This process requires a significantly large pool of available profiles to compare against. The data pool consists of *(a) archetype profiles* representing typical cases of medical conditions, defined and supervised by clinicians, *(b) patient's medical records* maintained by their owners and *(c) clustered profiles*  representing average cases extracted from groups of similar patients by machine learning algorithms .

The type of information that can be identified using profile analysis are suggestions about *(a) potential causes* for a medical condition *(b) clinical tests* to be taken to fill in missing pieces of information *(c) treatment options* and their empirical effectiveness.

In order to extract this information from a given set of medical records the algorithms need an understanding of what two distinct records have in common. In other words, they need knowledge about how to calculate the similarity between the different features of those records. This knowledge exists in the form of distance metrics. Clever definition and continuous improvement of different kinds of distance metrics is a key success factor.

When a new record enters the system, the data extraction process compares it with different subsets of the entire data pool, trying to find the most specific matches. Each match is qualified with a similarity rating (computed via distance metrics) to indicate how much both records have in common. The best matches are then selected for further analysis.

Depending on their individual situation patients are interested in (a) the causes of their medical condition or (b) applicable treatments to improve their well-being.

(a) Identifying potential causes of a medical condition
To find potential diagnoses for a new medical record, only profiles with an established diagnosis are included in the comparison process and resulting set of matches. Depending on the set of matches there are multiple scenarios.

The best possible scenario is to have a 100% match with an archetype profile and all other high ranking matches with individual patient or clustered profiles sharing the same diagnosis as represented by the archetype profile. This is the strongest indication for the causes of a medical condition that one might get.

Another, more likely scenario, is to have multiple high ranking matches sharing the same diagnosis and contra-indicating matches scoring very low.

Another scenario is to have multiple matches with different diagnosis that rank almost equally. In that situation it might be possible for the system to determine what kind of additional information is needed to get more specific matches. The system might suggest diagnostic tests that could help to narrow down the set of matches (differential diagnostics) or require the patient to enter more data.

(b) Finding treatments to improve well-being
With or without diagnosis, there are always measures available to improve a patient's well being - changes in diet, exercise and physiotherapy, pharmaceuticals or herbal medicine or even surgery. All of those are meant to alleviate or cure a persons symptoms. The choice between available treatments should be made according to evidence on their efficacy and risks. Overall treatments efficiency is measured as the average efficiency of all patients who have tried and rated the treatment. More specific treatment efficacy can be calculated for individual subgroups that have more in common with a particular case than the average of all patients. 

## Medical buddies
Medium will identify people with similar medical conditions and establish internal relationships between them. This will lead to the formation of groups of  "medical buddies", people who are very likely to learn and benefit from each others progress.

Based on the medical records and the tracking information of the analysis engine a [recommender system](https://github.com/bennidi/medium/wiki/recommender-system) will watch for important information added by users and automatically distribute those in form of recommendations.


