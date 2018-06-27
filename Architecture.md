The most commonly used multitier architecture is the three-tier architecture due to its simplicity and proven reliability, which is why we decided to base our architecture on this model. The Figure bellow illustrates the design of the BiGe-Onto architecture.

<img src="https://github.com/cenpat-gilia/BiGe-Onto/blob/master/docs/images/Architecture-BioOnto.png" alt="Architecture" style="width: 50px;"/>

# Input Data 
Data tier stores the underlying data independently of the business logic. In this case the data sets belonging to OBIS and GBIF both in DwC-a are transformed to RDF and subsequently exported in Turtle format as described in LINK!!. After that they are imported into GraphDB which supports different RDF serializations. GraphDB allows users to explore the hierarchy of RDF classes _Class hierarchy_, where each class can be browsed to explore its instances. Similarly, relationships among these classes also can be explored giving an overview about how many links exist between instances of the two classes _Class relationship_. Each link is a RDF statement where its subject and object are class instances and its predicate is the link itself. Lastly, users also can explore resources providing URIs representing any of the subject, predicate or object of a triple 

# Logic
Once the integrated data is available in GraphDB, it can be used and accessed by the logic and presentation layers. Some of the logic may be implemented in the data layer by reasoning over the triplestore although the reasoning is limited, that is why we need a higher level of expressiveness to reason. This is where \emph{BiGe-Onto} comes into play. In this tier the ontology allows the unequivocal identification of entities and the assertion of applicable named relationships that connect these entities. Specifically, BiGe-Onto fulfills the following roles:

* Explanation of content: the ontology allows the accurate interpretation of data from multiple sources through the explicit definition of terms and relationships in the ontology. 

* Query model: The query is formulated using the ontology as a global consultation scheme. 

* Verification: The ontology verifies the assignments used to integrate data from multiple sources. 

BiGe-Onto was developed following the _Single Ontology approaches_ these use a global ontology that provides a shared vocabulary for the specification of semantics, which allows all sources of information to be related to a global ontology. The global ontology can also be a combination of several specialized ontologies. A reason for the combination of several ontologies can be the modularization of a potentially large monolithic ontology.

The choice of this approach is due to the global ontology approaches can be applied to integration problems where all the sources of information to be integrated provide almost the same view in a domain as is the case of the domain of Biodiversity and Biogeography

# Presentation
One of the features provided by GraphDB is an assistant-type interface that guides users in the creation of various RDF data visualizations with different starting points. You can set the default graphics display with the full expressiveness of the SPARQL language to control which graphics data you want to display.

GraphDB allows us to solve many of the complicated problems that arise when dealing with life science data. This allows controlling the starting point of the visualization and creating more than one visualization on the same information. With this facility, the exploration of data, the analysis of data and the discovery of knowledge become easier and faster. So we can use the GraphDB facilities to infer relationships that are not explicitly established to get a complete picture of the data and gain additional knowledge about the links in our data sets. 