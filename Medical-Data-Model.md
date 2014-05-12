For the applicability of machine learning algorithms the input data = users medical data must conform to a certain model that allows comparison of features. This thread collects first ideas on what the building blocks for the medical data model could look like.

Symptom:
A symptom is a distinct identifiable condition described within a variable set of dimensions. Important dimensions are: Location in body, Quantity/Intensity, Quality (type of pain etc.)
From the (sub-)set of dimensions used of characterize a particular symptom, some are assumed to be fixed (do not change over time) others are variable in time (pain intensity, joint stiffness)


Chronologies
The majority of collected medical data will take the form of time lines, i.e. sets of tuples (x,y) where x is a time stamp and y is a value from the allowed range of values. Associating a range of value with a unit (pain intensity (1-10), mg, mm²) that provides the values semantics, creates a scale. Scales (unit+value range) are a fundamental concept for creating comparable data.

Assumption: Scales will always have a closed (but not necessarily discrete) range of values?!