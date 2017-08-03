The proposed architecture can be seen in Figure, it is divided into three layers: 

<img src="https://writelatex.s3.amazonaws.com/nztjmkvpfvzv/uploads/1572/14228798/1.png" alt="Architecture" style="width: 200px;"/>

# Input Data 

Here are the databases OBIS and SNDB, the data can be downloaded in CSV format, then this information is converted to RDF using [OpenRefine](http://openrefine.org/) tool where data inside these files are cleaned and converted to standardized data types (dates, numerical values, etc.). Data are converted to RDF triples using [RDF Refine](http://refine.deri.ie/), which is an extension of OpenRefine, in this step is where the columns of the CSV file are mapped as instances of DwC classes. Every resource must have a URI that can be used to link that resource to other resources both within this dataset and others anywhere on the web. The base URI that is common to the main classes is: **bio-onto:http://www.cenpat-conicet.gob.ar/ontology/** in the CSV file we have a column with unique identifier, “ID”, to use as unique values in identity URIs, we will use GREL (General Refine Expression Language) to generate a new URI, the expression that we defined is **"occurrence/"+value.urlify()** this concatenates to the base URI the string **"ocurrence/"** along with the value of the ID, then a URI generated after applying the expression would look like this: bio-onto:occurrence/valueID.

The resulting RDF to describe an occurrence is:

`SUBJECT -> bio-onto:occurrence/f6bbf85d-85ea-4605` 

`PREDICATE -> rdf:type `

`OBJECT: -> dwc: Occurrence`