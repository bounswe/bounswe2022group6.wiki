# What is DBpedia
DBpedia is a knowledge base resembling an open knowledge graph.
DBpedia has a large number of classes that have a wide range of properties related to each other stored in a machine-readable way.
This classification allows the users to extract necessary information using an SQL-like language.
# Why do we want to use it?
After somehow analyzing a text and labeling it with the labels used in DBpedia, searching a related text using these labels would be convenient.
For example, if one of the labels of the text is chronic cough. The disease class has a property called symptoms. This label can be used to search for the texts that have chronic cough as a label or
alternatively, texts that have a label that has the chronic cough as the symptom property, like chronic obstructive pulmonary disease.
# Alternatives
We can use another ontology for a more in-depth classification of symptoms or diseases.
Alternative ontologies can be found at [BioPortal](https://bioportal.bioontology.org/ontologies)
# Related Requirements
- A way to analyze given texts semantically to label them.
- A selection algorithm to decide which text to recommend given the set of labels for a more convenient semantic search.

# Related Links:
- [DBpedia](https://www.dbpedia.org/about/)
- [BioPortal](https://bioportal.bioontology.org/)
- [What is an ontology](https://www.ontotext.com/knowledgehub/fundamentals/what-are-ontologies/)
- [A short video on how to use DBpedia](https://www.youtube.com/watch?v=BmHKb0kLGtA&ab_channel=JohnM)