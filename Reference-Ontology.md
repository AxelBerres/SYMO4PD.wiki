The SYMO4PD project aims at developing an innovative system of collaborative system design editors which employ a common ontology. Reference ontologys provides semantic references for objects and relations in these design models. Thereby, the SYMOP4PD system facilitates the exchange of model objects and relations according to their meaning.
If a group of system designers uses a reference ontology it must contain at least all concepts which are relevant for more than one designer of that group. Accordingly, the scope of the system models and the reference ontology are similar.
##Differences between the reference ontology and design models
Whereas design models are used to prescribe a new or evolved product before it becomes reality by implementation or manufacturing, the reference ontology describes system components and their relations and characteristics but do not contain the topology and states of the designed product.

|Reference Ontology|Design Model|
|------------------|------------|
|Descriptive|Prescriptive|
|Open World Assumption|Closed World Assumption|
|Default groud air temperature is 20 ° C|The lowest considered groud temerature for a product is -40 °C|

Designers use the reference ontology to express that objects and relations represent the same thing or different thing. As ontology languages usually express semantics by logical relations between entities, a concept referenced by a model object has a context. This context can be used by the SYMO4PD system to recommend reference concepts for adjacent model objects or to recommend a suitable container for an imported object from another model.

##Application examples
* If a container object "e" from a design model references the ontology concept SystemComponent:Engine than the container object "w" which is connected to "e" is most probably the ontology concept SystemComponent:Wing.
* Designer A imports object "cd1" referncing SystemComponent:CompressorDisk the model of designer B. The SYMO4PD system looks for suitable container objects in the model of designer A. Designer B used the container object "ca1" referencing SystemComponent:CompressorAssembly which is not references in the model of designer A. However, the model of designer A contains a container object "ea" referencing SystemComponent:TurboEngineAssembly, which according to the reference ontology is a suitable container for SystemComponent:CompressorDisk which has an indirect part-of relation to it.
