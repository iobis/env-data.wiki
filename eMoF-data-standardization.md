OBIS-ENV-DATA identified three types of information that will be supported by the new eMoF Extension: (i) information related to sampling method and sampling effort; (ii) measurements linked to a biological occurrence and (iii) environmental measurements. Each of these will be described using a descriptive text string (measurementType); a value (measurementValue) using either a text string for facts or a numeric value for measurements; and, in the case of measurements, a unit expression (measurementUnit). These fields are completely unconstrained and can be populated with free text annotation. While free text offers the advantage of capturing complex and as yet unclassified information, the inevitable semantic heterogeneity (e.g. of spelling or wording) becomes a major challenge for effective data integration and analysis.
Standardization of descriptive terms that capture important observations and metadata elements is being addressed through the addition of three new terms: **measurementTypeID**, **measurementValueID** and **measurementUnitID**. 
These fields will be populated using controlled vocabularies referenced using Unique Resource Identifiers (URIs). Links to recommended vocabularies for these URI's are provided below:

## MeasurementtypeID

* Parameters: http://vocab.nerc.ac.uk/collection/P01/current or http://seadatanet.maris2.nl/v_bodc_vocab_v2/search.asp?lib=P01 or http://seadatanet.maris2.nl/bandit/browse_step.php To get an overview of all biological terms use: http://seadatanet.maris2.nl/bandit/browse_step.php?&step=009BE007117 

* Sampling descriptors: http://vocab.nerc.ac.uk/collection/Q01/current
* Maybe http://vocab.nerc.ac.uk/collection/P35/current/ ?

Creation of new biological terms and sampling descriptors: submit an issue here https://github.com/iobis/vocab/issues
Curation of new abiotic terms: submit an issue here: https://github.com/nvs-vocabs/P01


## MeasurementValueID
* Sampling instruments: http://vocab.nerc.ac.uk/collection/L22/current or http://seadatanet.maris2.nl/v_bodc_vocab_v2/search.asp?lib=L22

Curation of new instruments: submit an issue here: https://github.com/nvs-vocabs/L22

* Sampling instrument categories: http://vocab.nerc.ac.uk/collection/L05/current or http://seadatanet.maris2.nl/v_bodc_vocab_v2/search.asp?lib=L05
* Vessels: http://vocab.nerc.ac.uk/collection/C17/current or http://seadatanet.maris2.nl/v_bodc_vocab_v2/search.asp?lib=C17
    + This platform vocabulary is managed by ICES at http://vocab.ices.dk/Request/Login.aspx and synced with the BODC C17 vocabulary. 
* DOI of papers for methodologies

* Lifestage: http://vocab.nerc.ac.uk/collection/S11/current/ (if lifestage is moved to the eMoF: see- https://github.com/iobis/env-data/issues/2)
    + The lifestage vocabulary is managed by BODC, if it's impossible for you to map a life stage from your dataset, BODC can add a term

## MeasurementUnitID

* Units: http://vocab.nerc.ac.uk/collection/P06/current or http://seadatanet.maris2.nl/v_bodc_vocab_v2/search.asp?lib=P06

Curation of new instruments: submit an issue here: https://github.com/nvs-vocabs/P06

## Overview BODC webservice vocabs
* http://seadatanet.maris2.nl/v_bodc_vocab_v2/welcome.asp
* https://www.bodc.ac.uk/resources/vocabularies/vocabulary_search/


## BODC IDs relevant to OBIS
The following file contains BODC P01 (parameters) and P06 (unit) ids which are considered relevant to OBIS  https://github.com/iobis/env-data/blob/master/BODCmeasurementIDsRelevantToOBIS.xlsx?raw=true

