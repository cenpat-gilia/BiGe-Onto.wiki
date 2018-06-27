The core of the BiGe-Onto system is a domain ontology, also named BiGe-Onto, for Biodiversity and Biogeography. It extends the main classes of [DwC standard](http://rs.tdwg.org/dwc/terms/) by including more expressive concepts.

<img src="https://github.com/cenpat-gilia/BiGe-Onto/blob/master/docs/images/bige-ontoUML.png" alt="Architecture" style="width: 50px;"/>

BiGe-Onto has been designed as a reference ontology to semantically describe and guide the integration of OBIS and GBIF datasets. The BiGe-Onto development follows best practices for ontology building such as reusing existing concepts of well-known ontologies and guidelines from SABiO based on the main concepts of [OntoUML](https://github.com/nemo-ufes/ontouml-lightweight-editor). The formal ontology of BiGe-Onto defines OntoUML constructors by reusing classes and properties from DwC for focusing on occurrences and their surroundings, [FOAF](http://xmlns.com/foaf/spec/) for representing person, groups, organizations, [VoID](https://www.w3.org/TR/void/) for interlinking datasets, [Dublin Core](http://dublincore.org/documents/dcmi-terms/) for locations and metadata, Basic Geo Vocabulary [(WGS84 lat/long)](https://www.w3.org/2003/01/geo/) for information about spatially-located things and [ENVO](https://github.com/EnvironmentOntology/envo) for precisely describing environmental entities.

# Main Classes
The main classes, as shown in  previous Figure, are those from DwC: **dwc:Occurrence**, **dwc:Event**, **dwc:Taxon** and **dwc:Organism** previously detailed. Our ontology also reuses **foaf:Person**, **dcterms:Location** and  **void:Dataset**. Moreover, the following more specific classes, which are imported from ENVO Ontology, provide a more granular way of referring to environments in **bige-onto:Environment**

* **biome** (envo:ENVO_00000428): models an ecosystem to which resident ecological communities have developed adaptations, 

* **environmental material** (envo:ENVO_00010483)}: describes portions of environmental materials that are a fiat object which forms the medium or part of the medium of an environmental system,

* **environmental feature** (envo:ENVO_00002297): for material entities which determine an environmental system.

Other entities in this ontology are **bige-onto:Region** for describing an area of the ocean delimited by a latitude and longitude and thus being  completely characterized from environmental point of views, and **bige-onto:BioEvent** for specializing events associated to Biodiversity and Biogeography.


BiGe-Onto also defines and reuses a number of properties, not depicted at all in Figure.  
Since BiGe-Onto mainly describes occurrences, which are dependent on other concepts to exist, some of the following most important properties are defined linking such occurrences to others providing a more precise semantics:

* **bige-onto:associated**: each occurrence is described based on an existence of an organism. Such organism is related to a taxon by means of **bige-onto:belongsTo**.

* **bige-onto:has_event**: occurrences occur  during an event at a location (**bige-onto:has_location**), which is also caracterised (**bige-onto:caracterizes**) by a specific environment. In addition, biome, material and feature describe environments through **byBiome**, **byMaterial** and **byFeature**, respectively.

* **dwciri:recordedBy**: this property provides information about persons, who have recorded an occurrence. It is also reused from the DwC URI namespace and enables non-literal ranges for its analoguos with DwC, **dwc:recordedBy**.

* **bige-onto:memberOf**: for identifying  RDF datasets where the records belong to.

More properties such as **dwc:genus**, **geo:lat**, **foaf:name** and **void:sparqlEndpoint**, among others, are also reused from the vocabularies specified above.
In this way, BiGe-Onto focuses on most of the scientific and technical vocabulary required to achieve a semantic understanding of the most commonly used terms in Biogeography and Biodiversity. 

Following best practices for publishing ontologies, our ontology is available [here](https://github.com/cenpat-gilia/BiGe-Onto/blob/master/ontology/bige-onto.owl) and the documentation can be consulted in the following [link](http://crowd.fi.uncoma.edu.ar/cenpat-gilia/bigeonto/). 

 
