#How it works

As explained [here](https://github.com/bennidi/medium/wiki), Medium works by comparing medical profiles of patients in order to identify helpful information and make that information accessible to the appropriate recipients. This process requires a significantly large pool of available profiles to compare against. The data pool consists of (a) archetype profiles representing typical cases of medical conditions, defined and supervised by clinicians, (b) patient's medical records maintained by their owners and (c) virtual archetype profiles computed by clustering algorithms to represent average cases extracted from groups of similar patients .

The type of information that can be identified using profile analysis are suggestions about (a) potential causes for a medical condition (b) clinical tests to be taken to fill in missing pieces of information (c) treatment options and their empirical effectiveness.

In order to extract this information from a given set of medical records the algorithms need an understanding of what two distinct records have in common. In other words, they need knowledge about how to calculate the similarity between the different features of those records. This knowledge exists in the form of distance metrics. Clever definition and continuous improvement of different kinds of distance metrics is a key success factor.

When a new record enters the system, the data extraction process compares it with different subsets of the entire data pool, trying to find the most specific matches. Each match is qualified with a similarity rating (computed via distance metrics) to indicate how much both records have in common. The best matches are then selected for further analysis.


> Suggestions = Speaking in probabilities
It is important to understand that the extracted information are (almost) never a yes-or-no type of information but rather an expression of probabilities. Due to the enormous complexity of human biological processes, actually most of the applicable medical knowledge is statistical in nature.
Assuming that all life forms (on earth :) are essentially governed by processes of the cells they are made of and that those cells are essentially just (complex) systems of proteins manufactured from blueprints (DNA/RNA). The only complete model of understanding the symptoms of a medical condition would be to consider all of the DNA and resulting protein availability in the entire body.

## The recommender system
Based on the medical records and the tracking information of the analysis engine a [recommender system](https://github.com/bennidi/medium/wiki/recommender-system) will watch for important information added by users and automatically distribute those in form of recommendations.

## Medical buddies
Mediums will identify people with similar medical conditions and establish internal relationships between them. This will lead to the formation of groups of what Medium refers to as "medical buddies", people who are very likely to learn and benefit from each others progress.



# How Medium can be used

## Patients

### Find matching medical conditions

People with unexplained health issues are interested in all pieces of information that could help them to find a correct diagnosis. They can use Medium to find other people with similar issues who have a working diagnosis for their condition. They can inform themselves about relevant clinical tests, as well as medical specialists to consult.

### Find effective treatment

People with certain medical conditions are interested in all possible options that can be explored to improve their situation. They can use Medium to find people with the same diagnosis and get statistical information about what kind of treatment they use and how effective it is. They can expand their options by discovering what other patients like them have tried to treat their symptoms. And people are way more creative than just taking pills and relying on services provided by the public health system.

## Clinicians
Clinicians are interested in the experiences and expertise of their colleagues as well as statistical information about related groups of patients. They can use Medium to browse medical stories of interesting patients and use virtual patients to make use of the recommender system.