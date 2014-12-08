Medium is a [crowd-sourced](Crowdsourcing), non-profit, open medicine platform that offers guidance for patients and doctors in their search for case-specific medical information. It's primary goal is to support and speed up the process of finding appropriate diagnoses and effective treatments. People can use Medium to:
* be the managers of their medical data (personal medical records)
* find and connect with related patients to create personal networks of peers
* learn from the experience of peer groups and individuals
* view statistics about efficiency & risks of treatments within their peer groups
* be notified about updates/progress in their network of peers
* help others with their own knowledge
 
> ***
> Related: [eHealth](http://en.wikipedia.org/wiki/EHealth) | [Medical Decision Support System]
> (Glossary#mdss) | [Crowdsourcing](Crowdsourcing) | [Recommender system](Recommender-System) | 
> [Patient Participation](http://en.wikipedia.org/wiki/Patient_participation)   
***

### Missed opportunities in health care
 The public health care system relies too much on a small group of experts, expensive medical infrastructure and profit-oriented companies to provide medical services to a continuously growing number of people. This creates increasing competition among patients for those limited resources, followed by an inevitable decline in quality of individual care. 
 
 In the field of health care, profit-oriented markets are not suitable drivers for creating simple and cost efficient medical solutions. From a shareholders point of view it is much more attractive to make a patient become a long-term consumer of medical services/products instead of a one-time customer.  For-Profit health service/product providers also have considerably low interest in the transparency of their markets because better informed patients will most likely consume less. 
 
 For patients this means that receiving appropriate medical attention and advice, finding diagnosis or treatment options can turn into a time consuming, costly and exhausting process. 
 
 Another major problem is that the system fails to recognize that every patient is an active agent in her/his recovery. Patients consult doctors, undergo clinical examinations and/or treatments and research for relevant medical information. Many of them become skilled and knowledgeable about the dynamics of their medical condition and usually end up with an extensive record of medical data. This accumulated knowledge and medical chronologies are a valuable source of information for other people with similar medical problems. It may save them time, money and suffering if appropriate diagnosis or treatment can be found more quickly. Furthermore, medicine is an empirical science and as as such medical decisions should be based on evidence generated from patient data. 
 
 If only all this knowledge and data were freely available...

### A solution based on open data and crowd-collaboration
> ...under the right circumstances, groups are remarkably intelligent, and are often smarter than the smartest people in them’... wisdom of crowds is derived not from averaging solutions, but from aggregating them (Surowiecki, J. (2004) The Wisdom of Crowds)

The idea of Medium is to crowdsource the creation of a non-profit, medical decision support system - an open medicine platform build on models expert medical knowledge, open medical data and machine learning.

Based on the comparison of [patient managed medical records](Glossary#phr) a recommender system identifies progress made by individual patients and distributes their discoveries to others with similar profiles. 

Statistical information extracted from the profiles of an [open data](http://en.wikipedia.org/wiki/Open_data) pool is combined with established medical knowledge to provide suggestions about causes for symptoms, possible treatments or recommended clinical examinations.

But apart from technological part of the idea, it is the combination of the following core principles that really make a difference.

 **openness and collaboration**<br />
 Medical knowledge building and decision making require analysis and interpretation of complex data. This is why lots of [collaborating brains](http://en.wikipedia.org/wiki/Wisdom_of_the_crowd) and [freely available data](http://en.wikipedia.org/wiki/Open_data) are needed as a foundation for building smart algorithms, knowledge bases and [collaborative filtering](http://en.wikipedia.org/wiki/Collaborative_filtering). Anonymous patient data and models of medical knowledge must be freely available to everyone to analyse and propose improvements.
 
 **non-profit organization**<br />
 Solve the conflict of profit oriented health care by building non-profit medical services with a community of volunteers. Found the project on trust and a culture of sharing and caring instead of financial revenues, customer success and shareholder value.
 
 **big-data and cloud technology**<br />
 Combine the powers of modern data processing technologies (nosql databases, map reduce, machine learning) with the potentials of cloud computing and create an open ecosystem for the evolution of algorithms.
 
 **continuous feedback**<br />
 Embrace change and support incremental improvement of the collected medical knowledge with an interactive system that learns from its community and incoming data.

> ***
Related: [Medical Decision Support System](Glossary#mdss) | [Machine Learning](Machine-Learning) | [Big data](http://en.wikipedia.org/wiki/Big_data)
***
 
Medium helps patients to manage their own [personal health record](Glossary#phr) and anonymously share it with the rest of the online community. 
Their individual collection of medical data is guided by models of medical expertise (developed mainly by physicians) and the knowledge gained from profiles of other patients. Each medical record is managed by its owner but consists of precise descriptions using medical terminology.
Machine learning algorithms compare and categorize people's medical records to find groups of related patients and extract knowledge from similar descriptions of medical problems or solutions.

 Patients can use this information to actively search for other patients with similar profiles to learn from their experience and share their own knowledge. An automated recommendation system uses this information to identify relative progress made by individuals and selectively distribute relevant knowledge to users with matching profiles. Thus, patients with similar [medical profiles](Medical-Profiles) automatically receive updates about the progress made by their [peers](Medical-Profiles#medical-buddies) such that individual discoveries quickly spread through the network.  

The collected medical profiles will also be used to compile *statistical medical knowledge*. These statistics are meant to guide users when assessing effectiveness of treatments, as well as alert them to potential risks, such as experienced side-effects or surgery complications.

Users of Medium can run interactive searches on a collection of symptoms to receive statistical information on related medical conditions and recommendations for possibly relevant clinical tests or potentially useful therapeutic means. It is also possible to save specific search requests in order to receive updated results as soon as other users add new information.

Medium aims to include and promote approaches of alternative medicine as well as any other method that people invent for themselves as long as there is evidence for its effectiveness among the user base.

Go on to read more about 
+ [How it works](How-it-works)
+ [The mission statement](Mission-Statement)
+ [How Medium is different](FAQ#how-we-make-a-difference)


# Project planning
There is no established and detailed project plan which can be followed to successfully develop the project. There are of course many ideas floating around and a foreseeable set of steps to be taken, see [work in progress](#wip)

Github was chosen as a suitable home for the project because it promotes the idea of collaboration - everybody can fork the repository, contribute code or even her/his own project with it. Besides very efficient code management, github offers some simple yet powerful tools for team collaboration. And everything is accessible and open source right from the beginning. 

[Issues](https://github.com/mediumorg/medium/issues) are used to collect and develop ideas, index and document on/offline resources, track code issues etc. Issue labels and [milestones](https://github.com/mediumorg/medium/milestones) are used to organize issues into meaningful groups (see [mastering issues](https://guides.github.com/features/issues/index.html) for a detailed guide). Label indexation also allows for a good searchability.

| Label | Description |
| :---: | ----------- |
| [task](https://github.com/mediumorg/medium/labels/task) | Tasks describe work that needs to be done |
| [use case](https://github.com/mediumorg/medium/labels/use-case) | The development part of the medium platform will be use case driven, as such the term use case is in the ordinary software development sense of the term: A description of a set of user interactions necessary to complete a task that people want to accomplish with the medium platform. |
| [peer](https://github.com/mediumorg/medium/labels/peer) | We want to learn from what and how others are doing |
| [data](https://github.com/mediumorg/medium/labels/data) | Available medical data will help in the initial development phase |
| [non-profit](https://github.com/mediumorg/medium/labels/non-profit) | Mark a peer, medical service or other resource as non-profit |
| [commercial](https://github.com/mediumorg/medium/labels/commercial) | Mark a peer, medical service or other resource as commercial |
| [medical service](https://github.com/mediumorg/medium/labels/medical-service) | A medical service that users may consume directly |
| [discourse](https://github.com/mediumorg/medium/labels/discourse) | To follow the public discourse on topics related to medicine |
| [study](https://github.com/mediumorg/medium/labels/study) | If the issue references a study |

<a name="wip"></a>
## Work in progress

* Implementing a first prototype of an online tool to browse and manage medical data collaboratively. This is one of the major prerequisites to build actual data models with the help of physicians. The system will allow to store medical expert knowledge to subsequently apply that knowledge to stereotypical patient data for testing. The tickets to coordinate the development if this prototype are grouped by [this milestone](https://github.com/mediumorg/medium/milestones/1.0.0). 
* Build a network and spread the idea: Finding supporters and engaging with the community of users is an ongoing process of the entire project. Especially in the initial phase it will be important to get feedback and connect with people who want to push the project
* Start a crowd-funding campaign to make Medium a full-time project: To build a sophisticated system like Medium a stable core team is required. This team must be financed as people can not live from love and laughter. Hosting and other things will also consume money.

<a name="contribute"></a>
# Contribute
Medium can make use of virtually all support that somebody wants to give. From simple feedback in the projects issue list, code contributions, design suggestion, free licenses for interesting tools, hosting, to financial support. If you want to get involved you can use the [issue](https://github.com/mediumorg/medium/issues) list to submit your ideas and comments.

Here is a more specific list of possible contributions or necessary collaborations:

+ Javascript developers who want to code a full stack, data driven Javascript application
+ Experts in the field of medicine who want to contribute to the development of medical data models
  + Doctors or students of (alternative-) medicine
  + Nurses, physiotherapists etc.
+ Funding for Co-Working space in Berlin. The project's physical home is at the [Thinkfarm](http://thinkfarm.de/)
+ Support for crowd-funding campaign
+ Communications
  + Somebody who wants to manage the social media channels (facebook page, twitter)
  + Blogger: Write about open medicine, the progress of the project
+ Design work
+ Legal advice for founding of non-profit organization and running online medical services
+ Specialists for data privacy and security