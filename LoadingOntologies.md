# Loading Ontologies

Ontologies describe the traits that can be characterized (measured, estimated, etc) in a given crop. If an appropriate ontology does not exist for the crop in question, it has to be created. This can be a long and difficult task, as it can be difficult to find a consensus, especially in larger projects. 

Recommended tools for creating and editing ontologies are DAGEdit or Protege. 

If a suitable ontology is available, it can be loaded into Breedbase. Currently, only loading from the backend is supported for the initial loads. The ontology needs to be available in .obo format, which both DAGEdit and Protege can produce.

The loading script is in the Chado GitHub repo. Before the initial load, an entry has to be made in the cv table in the database:

```
   breedbase# insert into cv (name, description) values ('cvname', 'cvdescription');
```

as well as the db table:
```
    breedbase# insert into db (name, description) values ('dbname', 'dbdescription');
```

The dbname is often of the form CO_NNN for CropOntology ontologies. The dbname is used as a prefix for the numeric code of the term, such as 'GO:0001234' or 'CO_332:0063636'. 

The cvname has to match the cv name in the obo file.

To load the ontology, use the script ```gmod_load_cvterms.pl``` in the ```Chado``` repo at ```Chado/chado/bin/gmod_load_cvterms.pl```:

```
perl gmod_load_cvterms.pl 

```

