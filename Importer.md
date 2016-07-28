The _importer_ converts data from the specific input format to a graph typed by a particular meta-model. The result of the import is an _action graph_ (an instance of `TypedDiGraph` of the **ReGraph** Python library) and a collection of _nuggets_ typed by the action graph. 

Currently, the [**BioPAX**](http://biopax.org/) importer is implemented, and in the future, we would like to implement such an import from other standard biological data formats and from biological data described with natural language (using NLP techniques).

# BioPAX Importer

An instance of the `BioPAXImporter` class is initialised with the meta-model and the BioPAX data model ([Model in Paxtools docs](https://biopax.github.io/Paxtools/4.3.1/apidocs/org/biopax/paxtools/model/Model.html)).



Example of usage:
```
from bioruler.library.importers import BioPAXImporter

a = BioPAXImporter()
action_graph, nuggets = a.import_model("<path_to_your_biopax_file>.owl")
```