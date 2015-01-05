Medium is a crowd-sourced, __non-profit__, open medicine platform that offers guidance for patients and doctors in their search for case-specific medical information. It is like __social network for patients and doctors__ with an integrated wiki of medical knowledge combined __with tools for statistical analysis of medical data__. 

Founded on the principles of community collaboration, openness and big data technology, the Medium platform aims to speed up the process of medical decision making with _machine learning_, peer-reviewed _medical knowledge bases_ and mechanisms _to include the patient_ as an active agent into the medical decision process.
***
_Patients can use Medium to:_
* become the managers of their [personal health record](Glossary#phr)
* find and connect with related patients to create personal networks of medical peer groups
* learn from the experience of their peer groups or individuals
* view statistics about benefits & risks of treatments within their peer groups
* stay informed about updates/progress in their network of peers
* anonymously share their own data and knowledge to help others on their way

***
_Doctors can use Medium to:_
* explore statistics on symptoms and diseases to help with [differential diagnosis](http://en.wikipedia.org/wiki/Medical_diagnosis#Differential_diagnosis)
* evaluate statistics on benefits & risks of treatments for different groups of patients
* tap into the expertise of other doctors to get a second opinion on medical cases
* collaborate in the peer-review process of medical knowledge to share and learn with the community
* take an active part in the medical education of patients, students of medicine and others

<br />

| Related topics |
|:--------------:|
|[eHealth](http://en.wikipedia.org/wiki/EHealth) \| [Patient Participation](http://en.wikipedia.org/wiki/Patient_participation) \| [Recommender system](Recommender-System)|

# Missed opportunities in health care
 The public health care system relies too much on a small group of experts, expensive medical infrastructure and profit-oriented companies to provide medical services to a continuously growing number of people. The result is an increasing competition among patients for those limited resources, followed by an inevitable decline in quality of individual care. 
 
Furthermore, In the field of health care, profit-oriented markets are not suitable drivers for creating simple and cost efficient medical solutions. From a shareholders point of view it is much more attractive to make a patient become a long-term consumer of medical services/products instead of a one-time customer. For-Profit health service/product providers also have considerably low interest in the transparency of their markets because better informed patients will most likely consume less. 
 
 For patients this means that receiving appropriate medical attention and advice, finding diagnosis or treatment options can turn into a time consuming, costly and exhausting process. 
 
 Another major problem is that the system fails to recognize that every patient is an active agent in her/his recovery. Patients consult doctors, undergo clinical examinations and/or treatments and research for relevant medical information. Many of them become skilled and knowledgeable about the dynamics of their medical condition and usually end up with an extensive record of medical data. This accumulated knowledge and medical chronologies are a valuable source of information for other people with similar medical problems. It may save them time, money and suffering if appropriate diagnosis or treatment can be found more quickly. Furthermore, medicine is an empirical science and as such medical decisions should be based on knowledge and evidence generated from patient data. 
 
 If only all this knowledge and data were freely available...

# Crowdsourcing an open data solution
> ...under the right circumstances, groups are remarkably intelligent, and are often smarter than the smartest people in them’... wisdom of crowds is derived not from averaging solutions, but from aggregating them. <br />(Surowiecki, J. (2004) The Wisdom of Crowds)

The idea of Medium is to __[crowdsource](Crowdsourcing) the creation of a non-profit__, [Medical Decision Support System](Glossary#mdss) - an open medicine platform built on models expert medical knowledge, open medical data and machine learning.

Medical knowledge bases are combined with information aggregated from the [open data](http://en.wikipedia.org/wiki/Open_data) pool of patient managed [medical records](Glossary#phr) to provide information about causes for symptoms, possible treatments or recommended clinical examinations. By means of profile comparison an automated system can identify progress made by individual patients and distribute their discoveries to others with similar profiles. 

> But apart from technological aspect of the idea, it is the combination of the following core principles that really [make a difference](FAQ#how-we-make-a-difference)

|![Unlocked](wiki/images/crowd.png)|![Gift economy](wiki/images/gift.png)|
|:-----------:|:-----------:|
| **collaboration** | **gift economy** |
| Medical knowledge building and decision making require analysis and interpretation of complex data. We rely on lots of [collaborating brains](http://en.wikipedia.org/wiki/Wisdom_of_the_crowd) to build medical knowledge bases and algorithms and make use of all individual patient experience. | We want to build, free, non-profit medical services with a community of volunteers. We found the project on trust and a culture of sharing and caring instead of ~~financial revenues~~, ~~customer success~~ and ~~shareholder value~~. |

|![Open Data](wiki/images/unlocked.png)|![OSS](wiki/images/oss.png)|
|:-----------:|:-----------:|
| **open data** | **open source**|
| Medical knowledge should be created in order to help people, its access must therefore be unrestricted. Medical decisions need to be based on evidence generated from patient data. All involved data needs to be freely available for the sake of transparency and to prevent missing out on good opportunities. | Open source code development allows anybody to contribute ideas and work. Code is designed, discussed, tested and revised by many people. Everybody can see what the code is doing, everybody can propose modifications. |

|![Data cube](wiki/images/datacube.png)|![Feedback loop](wiki/images/loop.png)|
|:-----------:|:-----------:|
| **big-data and cloud technology** | **continuous feedback** |
| Combine the powers of modern data processing technologies (nosql databases, map reduce, machine learning) with the potentials of cloud computing to create an open ecosystem for the evolution of algorithms and tools. | Embrace change and support incremental improvement of the collected medical knowledge with an interactive system that learns from its community and incoming data. |


|Read more about...|
|:---------------:| 
|[How Medium works](How-it-works) \| [Mission statement](Mission-Statement) \| [Machine Learning](Machine-Learning) \| [Big data](http://en.wikipedia.org/wiki/Big_data)\| [Medical Decision Support System](Glossary#mdss)\| [Recommender system](Recommender-System)|

<a name="project-planning"></a>
# Project planning
All project planning, development, testing is done in public spaces that allow anybody to see what is going on and participate actively. Currently in use are

* [github](https://github.com/mediumorg/): for code development, hosting of documents and research, feature planning
* [trello](https://trello.com/medium3): for high-level project planning, managing non-development related contributions
* [loomio](https://www.loomio.org/g/EedHvuAr/open-medicine-e-v): for democratic decision processes

###github
Github was chosen as a suitable home for the project because it promotes the idea of collaboration - everybody can fork the repository, contribute code or even start her/his own project with it. Github offers code management and [issue tracking](https://guides.github.com/features/issues/index.html), a wiki and static site hosting - and everything is accessible and open source right from the beginning. Thank you github!<br />

**Repositories**<br />
There are multiple repositories, each for a designated part of the project.

| Repository | Description |
|:-----|:-----|
|[Development](https://github.com/mediumorg/medium/issues)| Code development, features and technology|
|[Medical landscape](https://github.com/mediumorg/landscapes-of-medicine/issues)|Research on medical data, services, health providers|
|[organization](https://github.com/mediumorg/organization)|Documents, financial statements and other stuff related to the organizations legal entity|

**Issue tracking**<br />
Github [issues](https://github.com/mediumorg/medium/issues) are used to collect and develop ideas, index and document on/offline resources, track code issues etc. Issue [labels](https://github.com/mediumorg/medium/labels) and [milestones](https://github.com/mediumorg/medium/milestones) are used to organize issues into meaningful groups. Label indexation also allows for a good searchability.

| Label | Description |
| :---: | ----------- |
| [use case](https://github.com/mediumorg/medium/labels/use-case) | The development part of the medium platform will be use case driven, as such the term use case is in the ordinary software development sense of the term: A description of a set of user interactions necessary to complete a task that people want to accomplish with the medium platform. |
| [peer](https://github.com/mediumorg/landscapes-of-medicine/labels/peer) | We want to learn from what and how others are doing |
| [data](https://github.com/mediumorg/landscapes-of-medicine/labels/data) | Available medical data will help in the initial development phase |
| [non-profit](https://github.com/mediumorg/landscapes-of-medicine/labels/non-profit) | Mark a peer, medical service or other resource as non-profit |
| [commercial](https://github.com/mediumorg/landscapes-of-medicine/labels/commercial) | Mark a peer, medical service or other resource as commercial |
| [medical service](https://github.com/mediumorg/landscapes-of-medicine/labels/medical-service) | A medical service that users may consume directly |
| [discourse](https://github.com/mediumorg/landscapes-of-medicine/labels/discourse) | To follow the public discourse on topics related to medicine |
| [study](https://github.com/mediumorg/landscapes-of-medicine/labels/study) | If the issue references a study |

###Trello
Trello is a lean and clean solution for managing lists of information items on a dashboard like screen. Dashboards can be public and unlimited users can colloaborate. The basic account is free of charge - which is great. Thank you Trello!

| Board | Description |
|:-----|:-----|
|[Project planning](https://trello.com/b/tH1XBl7e/medium-project-planning)|Trello board for high level project planning|
|[Contributions](https://trello.com/b/I3o3m2Ix/medium-contribute)|Organization of contributions by topic|
|[Public Relations](https://trello.com/b/2dMf52AF/medium-public-relations)| Keeping track of stakeholders and other actors in the field of eHealth/medicine as well as potential promoters, patient networks etc. This board is also used to organize public facing (social) media.|

###Loomio
[Loomio](http://boingboing.net/2014/03/19/loomio-democratic-decision-ma.html) is a great, open source tool for lean management of group decision processes. Groups of people can initiate proposals, discuss them and finally vote on it. Members can easily create sub-groups for more detailed discussions and everybody can participate in any issue of her/his interest. Every member of the organization will be a member of the [open medicine group](https://www.loomio.org/g/EedHvuAr/open-medicine-e-v).

<a name="wip"></a>
## Work in progress

* Implementing a first prototype of an online tool to browse and manage medical data collaboratively. This is one of the major prerequisites to build actual data models with the help of physicians. The system will allow to store medical expert knowledge to subsequently apply that knowledge to stereotypical patient data for testing. The tickets to coordinate the development if this prototype are grouped by [this milestone](https://github.com/mediumorg/medium/milestones/1.0.0). 
* Build a network and spread the idea: Finding supporters and engaging with the community of users is an ongoing process of the entire project. Especially in the initial phase it will be important to get feedback and connect with people who want to push the project
* Plan a crowd-funding campaign to make Medium a full-time project: To build a sophisticated system like Medium a stable core team is required. This team must be financed as people can not live from love and laughter. Hosting and other things will also consume money.

<a name="contribute"></a>
# Contribute
It can not be emphasized enough that Medium is a crowd-sourced project, meaning that anybody is invited to participate and contribute. We welcome anything: submissions of feedback and ideas, support with data collection, code contributions, design work, licenses for tools, free hosting, financial support. 
___
You know a great site that offers medical information or services and would like to see some of its features in medium? Submit your idea [here](https://github.com/mediumorg/landscapes-of-medicine/issues).

You are a web-designer with some spare time? You know twitter bootstrap or a similar css framework. You want to design a logo? Please offer your contribution [here](https://github.com/mediumorg/medium/issues).
___
For a **detailed list of possible contributions** please visit [this trello board](https://trello.com/b/I3o3m2Ix/medium-contribute) or [support requests](https://github.com/mediumorg/medium/labels/help-wanted) in this repository. If you have questions about the project or if you want to know how you can help please contact us via `healthshare(at)posteo(dot)de`

<a name="license"></a>
# License
An appropriate license still needs to be found. It will most likely be a creative commons license that prohibits use in commercial ways but does not restrict use otherwise.