# Finnish Medium of Performance Ontology & Finnish Musical Instrument Ontology

Project on developing a new dataset of multilingual linked data ontologies for better implementations in the semantic web and available for many types of organizations. Built on the information of the current Finnish medium of performance vocabulary [SEKO](https://finto.fi/seko/fi/). 

Project title: - "Suomalaiset musiikin kulttuuriperinnön tietoaineistot ja soitinkokoelmat – löydettävyyden, yhteentoimivuuden, saavutettavuuden ja vaikuttavuuden tukeminen metatiedoilla"   (_Finnish musical cultural heritage data and instrument collections - metadata supporting findability, interoperability, accessibility and impact_)

## Project objective

To develop an analyzed multilingual dataset to support Finnish music content and instrument cataloging, description and preservation of cultural heritage in the Finnish organizations. Study the evolution of Finnish musical instrument vocabularies.

Working titles for the datasets:

- "Suomalainen esityskokoonpano-ontologia" -  "Finsk ontologi för  musikbesättning" -  "Finnish Medium of Performance Ontology" --> Approved prefix fmpo:
- "Suomalainen soitinontologia" - "Finsk ontologi för musikinstrument" - "Finnish musical instrument ontology" - Planned prefix suso:

## Purpose

To provide for the Finnish GLAM network of libraries, archives and museums and any other organisations for their descriptions of music content and instrument collections an easily accessible, usable, interoperable and reasonably comprehensive controlled vocabulary. Added value is brought with the Swedish and English labels and mappings to the corresponding concepts in widely used international sources such as [Wikidata](https://w.wiki/5jrV), [Library of Congress Medium of Performance Thesaurus for Music LCMPT](https://id.loc.gov/authorities/performanceMediums.html), [YSO-ontology](https://finto.fi/yso/en/), and the [MIMO Thesaurus of musical instrument names](https://vocabulary.mimo-international.com/InstrumentsKeywords/en/). 

Specific emphasis will be made to include traditional Finnish musical instruments extensively to support the long term preservation of the Finnish cultural heritage data. Incorporating these would transform the information in the curent vocabularies from a general hierarchical listings of terms into a dataset providing a definitive linked-data reference for Finnish-Karelian instruments — a unique international contribution that no other national ontology is offering, and one that strongly justifies further investment. The dataset will further provide a basis for music related knowledge graphs, research and music education.

## Documentation

[Datamodel](datamodel/README.md)  
[Masterdata structure](masterdata/README.md)  
[New and deprecated concepts in Masterdata](doc/README.md)   
[Instrument classification](classification/README.md)  
[Project Wiki](https://github.com/NatLibFi/SEKO/wiki/) (guidelines, plans, etc)  
Prefixes point to [fmpo:](./schema/fmpo/README.md)  and [suso:](./schema/suso/README.md)

[Sources for music instruments and their labels](https://github.com/NatLibFi/SEKO/wiki/0.02-Sources-for-music-instruments-and-their-labels)  
[Soitinnimien ohjeluettelo (2017)](https://github.com/NatLibFi/SEKO/wiki/9-Aidatrumpetista-zimbalomiin) (copy of archived version of the pevious vocabulary before Seko)  
[Music museums and instrument collections and music archives](doc/collections.md)  
[Other music instrument vocabularies and publications](doc/other-instrument-vocabularies.md)  

Read this documentation as web pages at [https://natlibfi.github.io/SEKO/](https://natlibfi.github.io/SEKO/)

## Activites

**Go to** [previous activities log](./activitynotes.md)

### 2026-12 DECEMBER

**Week 49**

- Finished updating the Masterdata table with the preliminary suso: ontology data. Several new columns were added for suso: use.
- Finished moving values from the altLabel and hiddenLabel rows to the concept row. As a result, there are now 1284 concept rows in the table.
- Finished the creation of the founding SUSO-ontology based on the musical instrumens in the KOKO ontology:  suso: [version 0-0-2 in turtle](./schema/suso/0-0-2/suso-2026-12-03-113700.ttl), including a temporary [hierarchy listing](./schema/suso/0-0-2/suso-hierarchy.md).
    - Note, that the turtle-file has the mappings to SEKO, KOKO, YSO, LCMPT, LCSH, MIMO, etc, and the annotation properties. The hierarchical list is available for prelimany browsing and error detection purposes. 
- A comparison of properties for a "medium of performance" concept vs. "musical instrument" concept needs to be written. (same kind of comparison would be with LCMPT vs LCSH).  
- Decisions rules for which concepts and groups are to be included in each of the ontologies will be documented later.

**Week 50**

- Start working on SUSO v0-0-3. Change the minting of SUSO-IDs to be independent of KOKO IDs. ID format as "s" + 6-digits with leading zeros. Add a new topConcept for the non-hierarchical grouping concepts.
- Registered the suso: prefix at purl.org.   So [https://purl.org/suso/$1](https://purl.org/suso/$1)  works now. To browse a preliminary version of the first test draft, see [https://purl.org/suso/0-0-2/](https://purl.org/suso/0-0-2/) (Please note, the temporary ids will change later). 

**Week 51**

- With the help of AI created a program to searched finna.fi for MARC 382 fields. Traversed over 800.000 records.Started cleaning and analyzing the data. So far identified about 400 different instruments with about 83.000 mentions. Most common was "piano" (14548) the next were "violin", "orchestra", "guitar", "cello", "organ", "chimes", "ensemble", "mixed choir", "voice ensemble", "choir", "bowed intrument".  So far about a dozen not yet in the vocabulary. Added a couple of issues for new concepts. Also added to Masterdata table all the missing ensembles listed in the Metadata vocabulary under "ensemble" [mts:1100](http://urn.fi/URN:NBN:fi:au:mts:m1100). Added also to Wikidata.

**Week 52**

- Christmas break.

**Week 53**
- Analyzing finna.fi objects / musical instruments. Out of 580 different labels there are 228 different instruments. 110 instruments are new, not in Masterdata.
- Planning addtional Finna searches for MARC 511 fields and Instrument item and photo descriptions.
- Minted **670** new SUSO-identifiers which replace the earlier ones and updated Masterdata accordingly. Selected three groups for this batch:  1) the instruments that had a SUSO-id earlier (YSO-KOKO instruments); 2) instruments that were found as objects in [finna.fi](https://www.finna.fi/Search/Results?limit=0&lookfor=soitin&type=AllFields&filter%5B%5D=%7Eformat_ext_str_mv%3A%220%2FPhysicalObject%2F%22) search and were already in FMPO; 3) additional instruments and groups for the hierarchy and other groupings. No ensembles nor voices. Added a csv-list which has mappings to FMPO and SEKO if the instrument was in those. [New SUSO-ids](./masterdata/fmpo+suso-masterdata-SUSO-ID-MINT.csv). The more rare instruments in FMPO remain waiting for further analysis. The instruments found in finna.fi that were not listed will be added to masterdata next.

## Background

The project process is done in accordance with the Finnish expert group on music metadata (MUUSA) which maintains the Seko vocabulary.

Specific spatial and cultural information inside the current Seko instrument notes will be extracted and entered as structured linked data using e.g. YSO, YSO time, YSO-places ontologyies, Wikidata or Geospaces, etc. and formed as definitions and scope notes.

The Seko dataset consist of 1249 concepts of musical instruments and ensembles. The combination ontology KOKO has 143 musical instrument and 29 ensemble concepts (132 instruments and 26 ensembles in YSO).
The possibly added classification content scheme would be based on the MIMO English version of the Hornbostel-Sachs classification from 2011 and its addtions in 2018 which would be translated and entered in skos-format concept scheme with Finnish labels to support browsing the instruments by classification. 

Funding applications pending. Contact Jarmo Saarikko if you are interested in joining or sharing your expertise.  

## Data model of the vocabulary / ontology

- The FMPO datamodel (classes and properties) is currently work in progress. At first, the ontology will be a simple hierarchy, with mappings to other vocabularies and datasets when PIDs are available and to other external sources.
- The hierarchy matches closely the Hornboschel-Sachs classification published by the MIMO (Musical Instrument Museums Online network).
- The datamodel will be documented in SKOS turtle format.
- See the separate [Datamodel](datamodel/README.md) description page.
- Data model of the instrument ontology scheme will be matched with the YSO and MAO ontologyes and rules.
- **2026-11 Planned changes:** While the dataset will be forked into two separate concept schemes with different audiences and profiles (fmpo: and suso:) we will be testing an option to keep the data for both in the same masterdata table during the planning phase.

## Mappings

During the process we map items in Wikidata with the corresponding [SEKO-ID (P10063)](https://www.wikidata.org/wiki/Property:P10063). To support mappings, see also other identifiers in Wikidata  [LCMPT ID (P8516)](http://www.wikidata.org/entity/P8516) and [MIMO instrument ID (P3763)](http://www.wikidata.org/entity/P3763), [UNIMARC: Medium of Performance ID (P11214)](http://www.wikidata.org/entity/P11214">, [MusicBrainz instrument ID (P1330)](https://www.wikidata.org/entity/P1330). 

The [skos:MappingRelations](https://www.w3.org/TR/skos-reference/#mapping) properties will be used to link to external sources. Preferrably with exactMatch, but also closeMatch, broadMatch, narrowMatch and relatedMatch may be used when an exact match is not available.  

Current plan is to map each concept to Wikidata and to an external authority file. Wikidata mapping would be considered **mandatory**. The existing LCMPT mappings are checked and their coverage extended. Possibly map to any vocabulary that Finnish music archives and museums are currently using.

- Primary targets are Wikidata, LCMPT for fmpo: and Wikidata, LCSH, KOKO / YSO, for suso:.
- Secondary targets are  MIMO instrument vocabulary, Hornboschel-Sachs classification (maintained by MIMO).
- Other possible targets are Getty AAT (for instruments)
- Links to other sources describing the instrument and to help in content description may be added with the `rdfs:seeAlso` property.

## Classification

- See the separate document on the use of [classifications](classification/README.md)   in the ontology

## Library data: BIBFRAME and MARC21

For content description purposes the appropriate concepts in suso:/fmpo: could typed as  <b>[bf:MusicEnsemble](https://id.loc.gov/ontologies/bibframe.html#c_MusicEnsemble)</b>  or <b>[bf:MusicInstrument](https://id.loc.gov/ontologies/bibframe.html#c_MusicInstrument)</b> or [bf:MusicMedium](https://id.loc.gov/ontologies/bibframe.html#c_MusicMedium)</b>.

- Classes  `seko-meta:MusicInstrument` and `seko-meta:MusicEnsemble` were added in version 0-0-4 of the **fmpo:** datamodel and these were mapped to the corresponding Bibframe classes.

In MARC21 data records the labels of **fmpo:** concepts can be used in the [382 field](https://www.loc.gov/marc/bibliographic/bd382.html) and other fields.
In the [MARC21 source code list](https://www.loc.gov/standards/sourcelist/musical-instrumentation.html) the identifier for the vocabulary is "**seko**"  (subfield $2 value)

See also related presentations about Finnish music vocabularies and content description - Events organized by the Music metadata expert group Muusa and the [IAML Finland](https://www.musiikkikirjastot.fi/pro/musiikkikirjastoyhdistys/):
>
- [Finto-palvelun ontologiat ja sanastot musiikinkuvailussa](https://doi.org/10.5281/zenodo.21360307) - presentation in [Musiikinkuvailutilaisuus 2021](https://www.kiwi.fi/spaces/muusa/pages/244252948/Musiikinkuvailutilaisuus+2021)
- [Musiikkiaineiston YSO-konversio](https://www.kiwi.fi/download/attachments/128090737/2019-09-26-Musiikkia-Melindassa-iltap%C3%A4iv%C3%A4-Saarikko.pdf?version=1&modificationDate=1569484203334&api=v2) presentation in  [Musiikkia Melindassa -iltapäivä 26.9.2019](https://www.kiwi.fi/spaces/melinda/pages/128090737/Musiikkia+Melindassa+-iltap%C3%A4iv%C3%A4+26.9.2019)
- [Musiikin YSO-konversion aikataulu ja toteutus](https://doi.org/10.5281/zenodo.22554004) presentation in [Musiikin kuvailupäivä 15.5.2019](https://www.kiwi.fi/spaces/melinda/pages/113246656/Musiikin+kuvailup%C3%A4iv%C3%A4+15.5.2019) - Event video available in [YOuTube](https://www.youtube.com/watch?v=JElaY2tvcNk) (4 hours).

## Museums and Archives

### Museums and instrument collections

#### Museoiden tallennus- ja kokoelmayhteistyöverkosto TAKO ry

- Network for Collections Management and Contemporary Documentation in Finland
   - [takoverkosto.fi](https://www.takoverkosto.fi/english/)
   - Responsible for data entries on [Music topics](https://www.takoverkosto.fi/tallennustyonjako/jako-aihealueittain/) is Sibelius museum in Turku, Finland.
   - This network has also projects developing content description in Finnish museums
   - Working group for technological and IT aspects of museum work [TAKOTech](https://www.takoverkosto.fi/poolit-ja-tyoryhmat/tyoryhmat/takotech/)

#### Finnish museums are already using the KOKO ontology

KOKO incorporates the MAO/TAO ontologies maintaned by the museums. -- A suggestion and an easy solution might be to include the whole FMPO into KOKO as its top conepts are YSO-concepts.

- Museum data is already imported to finna.fi system. The expansion of FMPO into a KOKO-compatible ontology would significantly improve the discoverability and cross-linkability of music-related materials (recordings, sheet music, archival materials and physical museum objects) in, for example, the finna.fi service.
- FMPO masterdata-table is already mapped to YSO-concepts. Thus it could be considered an "YSO-based ontology".
   - The Top Concept "esityskokoonpano" is currently not in YSO, BUT the two second level concepts are mapped: yso:p7110 "soittimet", yso:p1289 "esittäjät"
   - FMPO will be hierarchical and trilingual. What else would be needed to be able to include FMPO in KOKO?

#### Content description in Finnish Museums

- https://www.museovirasto.fi/fi/palvelut-ja-ohjeet/museoalan-kehittaminen
- Museovirasto 2015: [Suositus museoille ontologioiden,  luokitusjärjestelmien ja asiasanastojen käytöstä  versio 2.0](https://museovirasto-craft-assets-production.s3.eu-north-1.amazonaws.com/Arkisto-ja-kokoelmapalvelut/Julkaisut/suositus-museoille-2015.pdf)
- _**Suositus:** Ontologioita suositellaan käytettävän ensisijaisina välineinä museoiden objektien kuvailussa. Keskeisin objektien kuvailussa käytettävä ontologia on suomalaisia ontologioita yhdistävä KOKO-yleiskäsiteontologia ... KOKOn ohella voidaan käyttää myös muita ontologioita._
- **Suositus:** Suositeltavaa on käyttää laajasti käytettyjä ja tunnettuja **kansainvälisiä luokitusjärjestelmiä**.  Classification systems mentioned: [Outline of Cultural materials (OCM)](https://hraf.yale.edu/wp-content/uploads/2026/03/ocm-2025.pdf), Iconclass - also on [finto.fi](http://iconclass.org/48C7), IPTC NewsCodes: Subject Codes (for photographs) - all preferrably in ontologized versions.
- [Museoiden Finna](https://www.museovirasto.fi/fi/palvelut-ja-ohjeet/tietojarjestelmat/museoiden-finna) (Museovirasto)
  - FINNA - [Ohjeita museoille ja arkistoille](https://www.kiwi.fi/spaces/Finna/pages/90313798/Ohjeita+museoille+ja+arkistoille)
- Many museums are using the YKSA software  [User Guide](https://yksa.disec.fi/Yksa4/public/help/Museovirasto/?rd=0)

### MIMO Consortium

- [Specifications of the Common Data Model for the Description of Musical Instruments](https://mimo-international.com/documents/MIMO_Deliverable_%202.1_v1%202%20(2010-06-30).pdf), ECP-2008-DILI-538013, MIMO proect deliverable D-2.1, 2010-06-30, based on the LIDO data model v0.9.
- [Metadata Mapping and OAI-PMH Implementation Guidelines](https://mimo-international.com/documents/MIMO_WP2%20-%20D2%202%20Guidelines%20v1.0%20(2010-11-18).pdf) Deliverable D-2.2 2010-11-18

### Music archives

- For data, e.g. check the  Finna-LIDO import rules - [Finna LIDO profile](https://github.com/NatLibFi/finna-metadata-profiles/blob/main/LIDO/v0.2/lido-v1.1-profile-FINNA-v0.2.xsd)

## Networking

The project aims at networking internationally with professionals that are working with metadata and vocabularies related to musical instruments

- [IAML International Association of Music Libraries](https://www.iaml.info/),
  - [Cataloguing and Metadata Section](https://www.iaml.info/cataloguing-metadata-section/), [Linked Data Hub for Music Vocabularies Study Group](https://www.iaml.info/linked-data-hub-music-vocabularies-study-group/)
  - National section: IAML Finland [Musiikkikirjastoyhdistys](https://www.musiikkikirjastot.fi/pro/musiikkikirjastoyhdistys/) 
- [ICOM Music](https://icom.museum/en/committee/international-committee-for-museums-and-collections-of-instruments-and-music/) (previously CIMCIM) - International Committee for Museums and Collections of Instruments and Music, and its Working Group [Classification of Musical Instruments](https://icom-music.mini.icom.museum/resources/classification-of-musical-instruments/)
  - [Board members](https://icom-music.mini.icom.museum/board-members/)
    - [ICOM Finland](https://icomfinland.fi/)
  - [MIMO Musical Instrument Museums Online consortium](https://mimo-international.com/MIMO/about-mimo.aspx) - 250 instrument collections around the world, but not in Finland, yet.
  - [Musik- och teaterbiblioteket](https://musikochteaterbiblioteket.se/)  Swedish leading expert on music metadata and cataloging. Possible contact: music librarian [Pär Johansson](https://www.parjohansson.se/index.php?lang=en)
  - [Svenska musikbiblioteksföreningen](https://www.smbf.nu/) (IAML Sverige) - Se även https://metadatabyran.kb.se/amnesord-och-genre-form

## Data

The source data is is comprised of three datasets that will be worked in parallel and eventually can be combined into an unified interoperable lined data service.  

1. The current dataset of Seko of 1241 titles.
2. The Hornbostel-Sachs classification by MIMO which, when translated in Finnish, can be used as an optional browsing interface to the Seko instrument data as well as serve music and organological research and teaching.
3. A vocabulary of the Finnish-Karelian traditional instruments, many of them not currently available in online interoperable voacabularies, but are represented in Finnish collections and research publications and some of them available through finna.fi and Europeana.

Outside of the scope, but it might also be possible to develop this separately as an ontology of folk instruments of the peoples speaking [Finnic languages](https://en.wikipedia.org/wiki/Finnic_languages) or even a Scandinavian-Baltic-Finnic folk instrument ontology, which might be a valuable resource for research and collections.

### FMPO dataset - work in progress

* The content and structure of the current monolingual Seko dataset is decided by the [Finnish Expert Group on Music Metadata (MUUSA)](https://www.kiwi.fi/spaces/muusa/pages/91751314/Musiikin+metatiedon+asiantuntijaryhm%C3%A4+Muusa).
* As of 2026-06 the original dataset is maintained as MARC21 Authority files on the national metadata repository Melinda (ALEPH library system) hosted by the National Library of Finland. The data is transformed and exported in SKOS format (RDF) to the [Finto-data](https://github.com/NatLibFi/Finto-data/tree/master/vocabularies/seko) repository. This data is browsable through the [Finto ontology service](https://finto.fi/seko/en/) (a Skosmos system). The latest changes to the data were committed in 2021-09-28 and the metadata of the whole dataset was updated in 2025-05-21. The dataset automatic update process from MARC records in Aleph to SKOS on finto.fi was not working for a while, but it will be fixed during Autumn 2026.
* The editorial unfinished work in progress on the new multilingual FMPO dataset may be viewed "live" in the Google sheets. Occasionally we may take snapshots of this file in CSV format. This dataset is not yet available in RDF format. 
  * Live view: [fmpo-masterdata table](https://docs.google.com/spreadsheets/d/1pJH3UghucVpFdedI6F1QzHYE_kQMWmGe2wTm2LvYX4w/edit?usp=sharing) (5400+ rows, 37 columns) (updated to fmpo:)
  
