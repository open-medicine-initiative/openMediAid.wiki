A flexible, yet sufficiently formal data model for all relevant medical data forms the cornerstone in Medium's system. Different medical domains will need to be formalized into canonical models and mapped to appropriate storage technologies. This page discusses the single domains that need to be captured, including concrete proposals of syntax and semantic as well as storage technology selection or algorithmic implications.

# Technology
Medical data models necessarily comprise quite complex entities with probably lots of attributes, nested structures and relationships. Thus, a document oriented persistent storage and/or graph database are most likely the best choices for storing such models. But this general assumption might prove to be wrong for concrete models, so that technology selection is a matter that has to be addressed separately for each model.

Symptom:
A symptom is a distinct identifiable condition described within a variable set of dimensions. Important dimensions are: Location in body, Quantity/Intensity, Quality (type of pain etc.)
From the (sub-)set of dimensions used of characterize a particular symptom, some are assumed to be fixed (do not change over time) others are variable in time (pain intensity, joint stiffness)


Chronologies
The majority of collected medical data will take the form of time lines, i.e. sets of tuples (x,y) where x is a time stamp and y is a value from the allowed range of values. Associating a range of value with a unit (pain intensity (1-10), mg, mm²) that provides the values semantics, creates a scale. Scales (unit+value range) are a fundamental concept for creating comparable data.

Assumption: Scales will always have a closed (but not necessarily discrete) range of values?!