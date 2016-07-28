The _importer_ converts data from the specific input format to a graph typed by a particular meta-model. The result of the import is an _action graph_ (an instance of `TypedDiGraph` of the **ReGraph** Python library) and a collection of _nuggets_ typed by the action graph. 

Currently, the [**BioPAX**](http://biopax.org/) importer is implemented, and in the future, we would like to implement such an import from other standard biological data formats and from biological data described with natural language (using NLP techniques).

# BioPAX Importer

## BioPAX utils

The `biopax_utils.py` file contains the utilities for accessing and managing the BioPAX data with the help of [Paxtools](https://biopax.github.io/Paxtools/) Java library.

The `BioPAXModel` class is a wrapper around the Paxtools object representing the BioPAX data. Upon the initialization of an instance of the `BioPAXModel` class, with the help of the Python library `jpype`, Java virtual machine is started and all the necessary components of Paxtools are loaded into the Python objects.

The `BioPAXModel` class incapsulates the methods for accessing data from BioPAX, and mining the information that we are interested in. It also includes the `load` method which takes as an input path to the BioPAX file in OWL format and reads out the data into the model.

List of the methods available:
- `load(self, filename)` -- Import a BioPAX model from the file.
- `is_protein_family(self, reference_id)`
- `is_complex_family(self, complex_id)`
- `is_fragment(self, protein_id)`
- `is_flag(self, feature_id)`
- `is_residue(self, feature_id)`
- `is_fragment_feature(self, feature_id)`
- `protein_reference_to_node(self, protein_reference_id)`
- `region_to_node(self, region_feature_id)`
- `residue_to_node(self, residue_id, protein_id=None)`
- `flag_to_node(self, flag_id, protein_id=None)`
- `family_reference_to_node(self, family_reference_id)`
- `small_molecule_to_node(self, small_molecule_id)`
- `complex_to_node(self, complex_id)`
- `modification_to_node(self, reaction_id, target)`
- `get_modifications(self, physical_entities)`
- `residue_in_region(self, residue_id, region_id)`



## BioPAXImporter
An instance of the `BioPAXImporter` class is initialised with the meta-model and the BioPAX data model ([Model in Paxtools docs](https://biopax.github.io/Paxtools/4.3.1/apidocs/org/biopax/paxtools/model/Model.html)).


Example of usage:
```
from bioruler.library.importers import BioPAXImporter

a = BioPAXImporter()
action_graph, nuggets = a.import_model("<path_to_your_biopax_file>.owl")
```