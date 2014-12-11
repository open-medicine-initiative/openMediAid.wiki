Medium is a [crowd-sourced](Crowdsourcing), __non-profit__, open medicine platform that offers guidance for patients and doctors in their search for case-specific medical information. It is like __social network for patients and doctors__ with an integrated wiki of medical knowledge combined __with tools for statistical analysis of medical data__. 

Founded on the principles of community collaboration, [openness](http://opendefinition.org/) and [big data](http://en.wikipedia.org/wiki/Big_data) technology, the Medium platform aims to speed up the process of medical decision making with _machine learning_, peer-reviewed _medical knowledge bases_ and mechanisms _to include the patient_ as an active agent into the medical decision process.

Patients can use Medium to:
* be the managers of their [personal health record](Glossary#phr)
* find and connect with related patients to create personal networks of medical peer groups
* learn from the experience of their peer groups or individuals
* view statistics about benefits & risks of treatments within their peer groups
* stay informed about updates/progress in their network of peers
* anonymously share their own data and knowledge to help others on their way

Doctors can use Medium to:
* explore statistics on symptoms and diseases to help with [differential diagnosis](http://en.wikipedia.org/wiki/Medical_diagnosis#Differential_diagnosis)
* evaluate statistics on benefits & risks of treatments for different groups of patients
* tap into the expertise of other doctors to get a second opinion on medical cases
* collaborate in the peer-review process of medical knowledge to share and learn with the community

> ***
> [eHealth](http://en.wikipedia.org/wiki/EHealth) | [Medical Decision Support System]
> (Glossary#mdss) | [Patient Participation](http://en.wikipedia.org/wiki/Patient_participation) | [Recommender system](Recommender-System)
***

### Missed opportunities in health care
 The public health care system relies too much on a small group of experts, expensive medical infrastructure and profit-oriented companies to provide medical services to a continuously growing number of people. The result is an increasing competition among patients for those limited resources, followed by an inevitable decline in quality of individual care. 
 
Furthermore, In the field of health care, profit-oriented markets are not suitable drivers for creating simple and cost efficient medical solutions. From a shareholders point of view it is much more attractive to make a patient become a long-term consumer of medical services/products instead of a one-time customer. For-Profit health service/product providers also have considerably low interest in the transparency of their markets because better informed patients will most likely consume less. 
 
 For patients this means that receiving appropriate medical attention and advice, finding diagnosis or treatment options can turn into a time consuming, costly and exhausting process. 
 
 Another major problem is that the system fails to recognize that every patient is an active agent in her/his recovery. Patients consult doctors, undergo clinical examinations and/or treatments and research for relevant medical information. Many of them become skilled and knowledgeable about the dynamics of their medical condition and usually end up with an extensive record of medical data. This accumulated knowledge and medical chronologies are a valuable source of information for other people with similar medical problems. It may save them time, money and suffering if appropriate diagnosis or treatment can be found more quickly. Furthermore, medicine is an empirical science and as such medical decisions should be based on knowledge and evidence generated from patient data. 
 
 If only all this knowledge and data were freely available...

### A solution based on open data and crowd-collaboration
> ...under the right circumstances, groups are remarkably intelligent, and are often smarter than the smartest people in them’... wisdom of crowds is derived not from averaging solutions, but from aggregating them. <br />(Surowiecki, J. (2004) The Wisdom of Crowds)

The idea of Medium is to __crowdsource the creation of a non-profit__, [Medical Decision Support System](Glossary#mdss) - an open medicine platform built on models expert medical knowledge, open medical data and [machine learning](en.wikipedia.org/wiki/Machine_learning).

Medical knowledge bases are combined with information aggregated from the [open data](http://en.wikipedia.org/wiki/Open_data) pool of [patient managed medical records](Glossary#phr) to provide information about causes for symptoms, possible treatments or recommended clinical examinations. By means of profile comparison an [automated system](Recommender-System) can identify progress made by individual patients and distribute their discoveries to others with similar profiles. 

But apart from technological aspect of the idea, it is the combination of the following core principles that really make a difference.

 **openness and collaboration**<br />
 Medical knowledge building and decision making require analysis and interpretation of complex data. This is why lots of [collaborating brains](http://en.wikipedia.org/wiki/Wisdom_of_the_crowd) and [free data](http://en.wikipedia.org/wiki/Open_data) are needed as a foundation for building smart algorithms, knowledge bases and [collaborative filtering](http://en.wikipedia.org/wiki/Collaborative_filtering). Anonymous patient data and models of medical knowledge must be accessible to everyone to analyse and propose improvements.
 
 **non-profit organization**<br />
 Solve the conflict of profit oriented health care by building non-profit medical services with a community of volunteers. Found the project on trust and a culture of sharing and caring instead of financial revenues, customer success and shareholder value.
 
 **big-data and cloud technology**<br />
 Combine the powers of modern data processing technologies (nosql databases, map reduce, machine learning) with the potentials of cloud computing to create an open ecosystem for the evolution of algorithms and tools.
 
 **continuous feedback**<br />
 Embrace change and support incremental improvement of the collected medical knowledge with an interactive system that learns from its community and incoming data.


|Read more about...|
|:---------------:| 
|[How Medium works](How-it-works) \| [Mission statement](Mission-Statement) \| [Machine Learning](Machine-Learning) \| [Big data](http://en.wikipedia.org/wiki/Big_data)|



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