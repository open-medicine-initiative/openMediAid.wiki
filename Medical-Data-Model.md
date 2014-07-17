A flexible, yet sufficiently formal data model for all relevant medical data forms the cornerstone in Medium's system. Different medical domains will need to be formalized into canonical models and mapped to appropriate storage technologies. This page discusses the single domains that need to be captured, including concrete proposals of syntax and semantic as well as storage technology selection or algorithmic implications. The proposals are written in JSON which is the exchange format of choice.

## Technology
Medical data models necessarily comprise quite complex entities with probably lots of attributes, nested structures and relationships. Thus, a document oriented persistent storage and/or graph database are most likely the best choices for storing such models. But this general assumption might prove to be wrong for concrete models, so that technology selection is a matter that has to be addressed separately for each model.

## Catalogue of symptoms
A Symptom is the primary experience of a person with a medical condition, it is what they perceive is wrong with them and what eventually makes them consult medical experts. It is therefore vital to provide very good guidance in the process of identifying and describing symptoms.

### Symptom
A symptom is an identifiable sign of a certain medical condition [headache, joint-pain, nausea, skin irritation, itching, swelling ...]. Symptoms are described using a variable set of dimensions depending on the type of symptom [Location in body, Quantity/Intensity/Extension, Frequency, Duration. Dimensions can be optional or mandatory. A specific symptom will have a number of synonyms. 

### Dimension
A dimension is a specific aspect useful and/or necessary to precisely describe a symptom. A dimension has a set of values and optionally a unit of measure. Dimensions are a building block of the symptom catalogue.

Examples:

## Catalogue of syndromes
A syndrome is a set of symptoms that typically appear together and thus are assumed to have a common cause, which may or may not be known or well understood. Understanding causes and effectors is part of a syndrome's etiology. Describing the usual course of disease is called (etio-)pathology. When the cause of a syndrome is understood, effective therapy can be developed. Identifying the corresponding syndrome from a set of symptoms is the goal of the diagnostic process. This process can benefit substantially from statistical data on patients medical records.

Chronologies
The majority of collected medical data will take the form of time lines, i.e. sets of tuples (x,y) where x is a time stamp and y is a value from the allowed range of values. Associating a range of value with a unit (pain intensity (1-10), mg, mm²) that provides the values semantics, creates a scale. Scales (unit+value range) are a fundamental concept for creating comparable data.

Assumption: Scales will always have a closed (but not necessarily discrete) range of values?!