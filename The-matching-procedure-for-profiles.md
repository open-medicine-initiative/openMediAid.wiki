**How does the user find her peers?**

The core service of openmediate is to supply any user with a list of other users that are similar or relevant to her. This similarity concerns the symptoms and other features of the user's constitution. In the following the main aspects of this list-generating mechanism are described.

**1. Representing the constitution of the users**

When the users generate their openmediate-profile they are asked to fill out a structured form ([medical data editor](40)) whose items characterise the users medical consitution. Is designed according to the demands in the ticket [Create Medical Profile](4). An example would be an item corresponding to "pain", which would consist in enquiries concerning the location and the tissue where the pain occurs, the intensity with which the pain occurs, the type of pain and its frequency or conditions of appearance. Once an item is filled out it generates one or several medical finding that encode the information entered by the user. A finding could be an array. In the "pain" <a name="pain"></a> example the users's finding could look like this

|type of pain | location,          | tissue | trigger               |intensity
| --- |----|----|-----|---|
|stinging       | right shoulder  |  joint   |when moved      |"can hardly move, but sleep o.k."

The entries of the array are refered to as "particles" of the finding. After the form is completed the user is associated with a "profile" of such findings which represents all aspects of the user's constitution that she consideres relevant for her well being.


**2. How to find "interesting" profiles**

Assume for now that the user has such a "profile" of findings. The core mechanism that generates a list of potentially interesting other users for her combines the following three heuristics:

a) Given a tool that associates to each pair of users (to be precise their pair of sets of findings) a numerical value - called [general score](#genscore) - this heuristic orders all users in descending order with respect to the [value](#genscore) they score with the user, for which a list is to be generated. The first m members of this list are considered for presentation to the user. 

b) Consider a set of "[established illnesses](#estill)", each characterised by a set of findings and equipped with an [illness-specific score function](#illspecscore) and the list of users, ordered by their illness-specific score for the respective illness. Based on the user's illness-specific score for each such "established illness" a certain number of members of the respective illness's list of users - that additionally have a high [general score](#genscore) and/or [illness-specific score](#illspecscore) with the user - is considered for presentation to the user.

c) Given a method to find more [extrem cases](#excas) of the user's condition a list of such cases is considered for presentation to the user.

The resulting three lists of considered candidate-users are [recombined](#recomb) in a way that addresses how well each of the heuristics performed. The obtained ordered list is presented to the user. One way of deciding on the proportion of each heuristics candidate-users is to for example increase the proportion of users from method (b) if the user can be well-associated two one or two established illnesses. The three heuristics are explained in more detail in the following.

<a name="genscore"/>

**2.1 The general score**

The general score function consists of two parts. The first part is a list of [marginal score functions](#margscore) that allows to compare different types of findings. The second part is a list of [weights](#weights) for the aggregation of the marginal scores to the general score function. Consider the following example:

`set(user1) =(a1,b1,c1)`
`et(user2)=(a2,b2,d2)`

Each letter a,b,... corresponds to a type of finding. Note that the profile of user1 contains a type of finding that is not featured by that of user2 and vice versa (c1 and d2). To ease understanding and presentation the following notation seems more adequate

`set(user1) =(a1,b1,c1,{})`
`set(user2)=(a2,b2,{},d2)`

Given the [marginal score functions](#margscore) and the weights the general distance is computed as follows

`gscore(user1,user2)=(waa mscore(a1,a2)+ wab nscore(a1,b2)+ wa{} +wad mscore(a1,d2)+...+(waa+wab+wa{}+wad+...)`

mdist(.,.) represents the marginal distances between two types of findings. waa, wab, etc. denote the positive [weights](#weights). Note that the marginal distance between any classifies and an empty classifies {} is always one. The apropriate marginal distance for two types of findings is assumed to be selcted by mdist(.,.). The resulting sum is divided by the sum of the weights to ensure that the scale of general distances remains comparable over different subsets of findings. The maximal value for a marginal distance is 1, such that 1 is also the maximal possible general distance between two users.

An important challange to find a distance function that also addresses the [time dynamic of the medical consitiutions](47) of users.



<a name="margscore"/>

**2.1.2 The marginal scores**

There are several distinct comparisons possible. We exemplify the idea with the [example for "pain"](#pain). Then the marginal distance could look like this

`mdist_(pain)(pain1, pain2)= (w_pain* dist_typeofpain(type1,type2)+ w_location* dist_location(location1,location2)+ w_tissue * dist_tissue(tissue1,tissue2)+...)/(#particles)`

Most of these distances could be the trivial metric. For the location a 2-dimensional map of the body could be used, that fits into a ball of radius one. The distance in that case would be the euclidean distance of the coordinates. For the type of pain medically more similar types of pains could have a smaller distance than 1. The triggers of pain (always there, only when moved, only when strained, always but strain matters, less when moved) could also be allocated in a graph with different length of axises. For instance it seems reasonable to implement the function such that

`dist_trigger(only when moved, only when strained) < dist_trigger(only when moved, less when moved)`

The metriks for "trigger" and "typ of pain" could be represented by a matrix. 

What needs to be done:
1. specify for each type of finding a meaningful comparison, which leads to a numerical quantification of similarity between 0 and 1.

<a name="weights"/>
**2.1.3 The weights of the general score**

The weights used for the aggregation of the marginal distances are a central object of the general distance and decisive for its perfomance. There are several ways of kalibrating them. 

Ther first is to use medical expertise to asses, which kind of differences are more or less relevant to compare patients' constitutions. 

The second is a sanity test based of the "established illnesses". One such test could be to alternatingly perform a k-means cluster analysis - based on the general distance - and to adapt the weights such that the "established illnesses" are reproduced "well enough" as cluster centers. k would be equal to the number of "established illnesses" or slightly larger. 

The third is to regularly adapt the weight such that the general distance between users that declare each other usefull (via a tag and/or via fruitfull interaction) becomes smaller, while the one between "uninteresting" but highly ranked proposed users increases. This could be done weight by wheigt. A weight wab is decreased if the marginal distance between cooperating users user1 and user2 is larger than between say user1 and user3, while user3 is higher ranked in user1's list of proposed users. In the same spirit a weight wab is increased if the marginal distance between cooperating users user1 and user2 is smaller than between user1 and user3. It might be an improvement to monitor this adaptive kalibration by medical experts to improve the quality of such changes.

What needs to be done:
1. Find a meanigfull set of initial values for the weights
2. Implement and cary out one or many of the above kalibrations (using bootstraped versions of the established illnesses)


<a name="estill"/>
**2.2 The established illnesses**

There is a lot of medical knowledge on illnesses and their symptoms. One store for this knowlegde is the [ICD](30). It is the aim to incorporate at least some of this knowledge into the matching procedure. For this purpose a "complete" list of clearly diagnosable illnesses is translated into a set of profiles that characterise different stereotypical versions of these illnesses. 
<a name="illspecscore"/>
Each of these sets is combined with a specific numerical comparison, that is designed to quantify how similar a users set is to the "stereotype profiles" of the resepective illness. The stereotypes of an illness could be diverent variants of the symptoms of the same illness or differently treated developments. 

The users's profile is compared with each stereotype profile in terms of the illness-specific distance. If the minimum of the resulting distances is the smallest over all "established illnesses" the user is associated to that illness. 

The illness-specific distances can be more complex than the general distance function as they incorporate what is known about the illness and about how to diagnose it relyably.

What needs to be done:

1. Translate  [ICD](30) illnesses into lists of stereotypical profiles
2. Specify illnesspecific functions to compare user profiles with the illnesses



<a name="excas"/>
**2.3 The extreme cases**

It can be very fruitful for the user to get in contact with people that suffer from potentially the same illness but with a higher degree of intesity. The third heuristic identifies such users. This could be done via using "[established illnesses]("estill")" the user is associated with. Each such "established illness" could also be equiped with a method of identifying users that suffer from a more intense manifestation of the concerned condition. Alternatively some finding could have features that represent intensities and one could design a method that finds users that share the same findings as the user but in a higher intensity.


<a name="recomb"/>
**2.4 Recombining the heuristics**
A method is needed that integrates the suggested profiles of the three heurisitcs (general distance, established illnesses, archetypes). This method should favor suggestions of either heuristic that worked well. For instance more suggestions based on established illnesses could be included if the respective profile is very similar two one or two of those registered illnesses. For this comparable schemes for the assesment of the accuracy or succes of the used heuristics are needed. They could yield numerical values that determine the respective proportions of suggested profiles.
