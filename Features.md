<a name="personal-medical-profile"></a>
## Personal Medical Profile
[WIP]
* Organization personal medical data (medical history)
* Uses medical language for concise, unambiguous descriptions
* Can be used to generate different types of overviews (clinical facts sheets)
* Medical data can be visualized
* Helps to track certain features regularly to build time lines of symptoms


<a name="medical-peer-groups"></a>
## Medical Peer Groups
A very important feature of OpenMed is the automated formation of **networks of similar patients** because patients who are similar are very likely to learn and benefit from each others progress. These networks are called medical peer groups and each patient may be part of multiple of such networks.

Algorithms will scan incoming profiles for matches and establish tracking relations between similar profiles. The [recommender system](https://github.com/bennidi/OpenMed/wiki/recommender-system) will scan incoming data for especially useful information and automatically distribute it to the relevant peer groups using the track relations.

<a name="medical-data-editor"></a>
## Medical Data Editor
The administration of medical profiles is done with an interactive editor that can be used even by non-experts to describe medical facts in standardized medical language. The editor aims to provide guidance in the data collection process and helps to map textual and visual descriptions into the medical data model. Based on the data already entered by the user and meta data on existing medical profiles the editor make suggestions about what data could be of interest and how to make the case description more complete.