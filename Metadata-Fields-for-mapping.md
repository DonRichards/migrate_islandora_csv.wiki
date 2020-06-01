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

```yml
field_alternative_title:
  'dcterms:alternative'

field_edtf_date:
  'dcterms:date' # EDTF Converted to dateIso8601

field_edtf_date_created:
  'dcterms:created' # EDTF Converted to dateIso8601

field_edtf_date_issued:
  'dcterms:issued' # EDTF Converted to dateIso8601

field_description:
  'dcterms:description'

field_extent:
  'dcterms:extent'

field_identifier:
  'dcterms:identifier'

field_member_of:
  'pcdm:memberOf'
  mapping_type: rel

field_resource_type:
  'dcterms:type'
  mapping_type: rel

field_rights:
  'dcterms:rights'

field_subject:
  'dcterms:subject'
  mapping_type: rel

field_language:
  'dcterms:language'

field_genre:
  'dcterms:type'

field_physical_form:
  'dcterms:format'

field_edition:
  'rdau:P60329'

field_place_published:
  'relators:pup'

field_table_of_contents:
  'dcterms:tableOfContents'

field_dewey_classification:
  'dcterms:subject'

field_lcc_classification:
  'dcterms:subject'

field_subjects_name:
  'dcterms:subject'

field_temporal_subject:
  'dcterms:temporal'

field_geographic_subject:
  'dcterms:spatial'

field_isbn:
  'dbpedia:isbn'

field_oclc_number:
  'dbpedia:oclc'

field_local_identifier:
  'dcterms:identifier'

field_note:
  'skos:note'

field_weight:
  'co:index'

title:
  'dcterms:title'
```

## Person

```yml
name:
'schema:name'

description:
'schema:description'

field_person_alternate_names:
'schema:alternateName'

field_person_preferred_name/title
'Not sure' # Mrs.

field_person_preferred_name/given
'Not sure' # Virginia

field_person_preferred_name/middle
'Not sure' # Pearl

field_person_preferred_name/family
'Not sure' # Moore

field_person_preferred_name/generational
'Not sure' # Jr/Sr.

field_person_preferred_name/Credentials
'Not sure' # 

field_authority_link:
'schema:sameAs'

field_cat_date_begin:
'schema:birthDate'

field_cat_date_end:
'schema:deathDate'
```

## Subject

```yml
name:
  'schema:name'

description:
  'schema:description'

field_authority_link:
  'schema:sameAs'
```

## Extended Subject to include **Source Authorities**
```yml
name:
  'schema:name'

description:
  'schema:description'

field_authority_link:
  'schema:sameAs'

field_authority_link/title:
  'subject'

field_authority_link/source:
  'subject_authority'

field_authority_link/uri:
  'subject_uri'
```
### CSV needed

| subject             	| subject_authority 	| subject_uri                                       	|
|---------------------	|-------------------	|---------------------------------------------------	|
| "Gardens, American" 	| lcsh              	| http://id.loc.gov/authorities/subjects/sh85053123 	|