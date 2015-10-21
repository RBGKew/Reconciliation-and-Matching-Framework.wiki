This (work-in-progress) page lists technologies used in the project and a short description of where they are used / reasons for inclusion / possible alternatives.

##Spring
Provides the main application framework and handles dependency injection. A Spring XML configuration file is used to define the datasource, properties (fields in the data), and a set of transformers and matchers. Transformers are applied to the properties to transform the data prior to storage / matching and matchers define what constitutes a match (between two transformed property values).
An [open issue](https://github.com/RBGKew/Reconciliation-and-Matching-Framework/issues/1) suggests the consideration of YAML rather than Spring XML to define match configurations. 

##Lucene
Lucene provides a flexible (schema-less) data store for data read into the application.

## Open Refine
Not a dependency as-such, but the Reconciliation API (and the reconciliation concepts) are used in the project.

## Standard Java development tooling:
###Maven
###JUnit
###Cucumber
