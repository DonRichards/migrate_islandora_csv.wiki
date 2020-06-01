## Source Authorities as part of the default configuration.

| Machine Name 	| Full Name                                                                         	|
|--------------	|-----------------------------------------------------------------------------------	|
| aat          	| Art & Architecture Thesaurus                                                      	|
| cash         	| Canadian Subject Headings                                                         	|
| fast         	| FAST (Faceted Application of Subject Terminology)                                 	|
| gmgpc        	| TGM II, Genre and physical characteristic terms                                   	|
| lcsh         	| Library of Congress Subject Headings                                              	|
| lcshac       	| Library of Congress Children's Subject Headings                                   	|
| mesh         	| Medical Subject Headings                                                          	|
| nal          	| National Agricultural Library subject headings                                    	|
| rbgenr       	| Genre Terms: A Thesaurus for Use in Rare Book and Special Collections Cataloguing 	|
| rvm          	| Répertoire de vedettes-matière                                                    	|
| tgn          	| Getty Thesaurus of Geographic Names                                               	|
| tgm          	| Thesaurus for Graphic Materials                                                   	|
| lcgft        	| Library of Congress Genre/Form Terms                                              	|
| other        	| Other                                                                             	|

## Object

## Person

```yml
  name:
    properties:
      - 'schema:name'
  description:
    properties:
      - 'schema:description'
  field_person_alternate_names:
    properties:
      - 'schema:alternateName'
  field_authority_link:
    properties:
      - 'schema:sameAs'
  field_cat_date_begin:
    properties:
      - 'schema:birthDate'
  field_cat_date_end:
    properties:
      - 'schema:deathDate'
  changed:
    properties:
      - 'schema:dateModified'
    datatype_callback:
      callable: 'Drupal\rdf\CommonDataConverter::dateIso8601Value'
```

## Subject