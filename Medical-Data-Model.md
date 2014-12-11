A flexible, yet sufficiently formal data model for all relevant medical data forms the cornerstone in Medium's system. Different medical domains will need to be formalized into canonical models and implemented with appropriate storage technologies. This page explains the single domains that need to be captured, including concrete proposals of syntax and semantic as well as storage technology selection or algorithmic implications. The proposals are written in JSON which is the exchange format of choice.

## Diagnostics
To support diagnostic processes the most relevant entities describe the symptoms a patient may have, the syndromes that may be the cause of a set of symptoms and many clinical measurements/tests. 

Each symptom of a malfunctioning of the body is described within a varying set of attributes like locality, intensity, tissue type, frequency etc. Not every attribute is applicable to every symptom, not every applicable attribute is mandatory and there may be consistency rules to restrict certain combinations of attributes.

Clinical measurements/test results are much easier to describe as they are measured in a known unit without many ambiguities or variations to account for.

Because there will be a growing number of different types of relations between symptoms, clinical measurements and syndromes a property graph seems to provide an appropriate model. 

![First draft of medical data model](images/mpg.png)](images/mpg.png?raw=true, "First draft of medical data model")

A formal model to associate an arbitrary number of attributes to a symptom could be based on a tagging mechanism where each tag is the canonical representation of a single attribute. Tags are arranged into hierarchies and may define different types of relations to other tags. Tags may define variables which are populated with concrete values when the tag is applied to an instance of a symptom.

```javascript

// example of a tag hierarchy
{
  id: 32144324,
  name: tissue,
  desc: a specific type of tissue.
  children:[
  {
    id: 321443241,
    name: bone,
  },
  {
    id: 321443241,
    name: skin,
  }
}

// example of symptom definition
{
sid:1287349834329
cname: pain
attributes:{
  locality:{ required:true },
  type: { required:true },
  intensity:{ required:false }
  frequency: { required:false},
}

// example of a concrete symptom instance: joint pain in left wrist
{
sid: 1287349834329,
cname: pain
attributes:[
 { id: 12332, name: wrist, side:left},
 { id: 12333, name: joint},
 { id: 123211, name: pulsating pain },
 { id: 4323, name: intensity, value: low},
 { id: 43234, name: frequency, value: daily}
]
```

Symptom chronologies
The majority of collected medical data will take the form of time lines, i.e. sets of tuples (x,y) where x is a time stamp and y is a value from the allowed range of values. Associating a range of value with a unit (pain intensity (1-10), mg, mm²) that provides the values semantics, creates a scale. Scales (unit+value range) are a fundamental concept for creating comparable data.

Assumption: Scales will always have a closed (but not necessarily discrete) range of values?!