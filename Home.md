Welcome to the rdfsummit5 wiki!

## Summary

* Dates: March 10-16, 2024
* Venue & Accommodation: [Okuma resort](https://okumaresort.com/) in [Okinawa](https://maps.app.goo.gl/hTbM7Xrjxvtx5N7T6)
* Host: Database Center for Life Science ([DBCLS](http://dbcls.rois.ac.jp))

## Results

* [Discussion notes](https://docs.google.com/document/d/141lxtU7CtHHZq2VR5Veqzo-U7InK0FE9YI4iPqJhCLw/edit?usp=sharing)
* [Wrap up slides](https://docs.google.com/presentation/d/1vfpmbN-A6lmZ7r3dYtts5St8x4fOpSnsrGEcx70L0uc/edit?usp=sharing)
* [Google drive](https://drive.google.com/drive/folders/1Gq3wu0-8oyMJpbahauTVDLSoEnDbyp20?usp=sharing)

## Objectives

**TL;DR:** The objective of this meeting is to innovate the integration of knowledge graphs and genome graphs to advance data science and genomics.

The international [BioHackathon](http://biohackathon.org/) community has collaborated for years on producing high-quality knowledge graphs in the life sciences. These graphs are interconnected through links, typed with ontologies, and modeled to capture complex data structures accurately. Despite these advancements, the challenge of executing queries and obtaining comprehensive results persists for end-users.

Recent developments provide opportunities: greater use of JSON-LD could leverage the JSON ecosystem for efficient data retrieval, like OpenSearch, and making use of the upper-level model layer from Biolink could facilitate the aggregation of data within the same category. These approaches would enable data scientists and application developers to combine heterogeneous data more effectively for analysis and to provide services. Concurrently, with many complete genomes already assembled, we are poised to construct and interpret pangenomes.  Integration of pangenome and multi-omics data will be key to relating sequence to phenotype.

Examples of resources that can be deployed:

* Resource layer
  * [RDF-portal](https://rdfportal.org/): hosts knowledge graphs that directly reflect the data structures of original databases.
  * [RDF-config](https://github.com/dbcls/rdf-config/): a YAML-based automation tool for generating queries, validators, and visualizations, and for configuring a GraphQL endpoint with [Grasp](https://github.com/dbcls/grasp).
* Model layer
  * [Biolink](https://biolink.github.io/biolink-model/categories.html): provides models of upper-level biological concepts with ontologies to map from knowledge graphs.
  * [LinkML](https://linkml.io/): a YAML-based modeling tool that outlines upper-level models and facilitates the generation of schemas in various formats.
* Application layer
  * [InterMine](http://intermine.org/) provides a generic framework and user interfaces for querying integrated data models.
  * [Pangenome](https://humanpangenome.org/) reference genome graphs and toolkits such as [vg](https://github.com/vgteam/vg), [pggb](https://github.com/pangenome/pggb), [minigraph](https://github.com/lh3/minigraph), and [cactas](https://github.com/ComparativeGenomicsToolkit/cactus), along with analysis tools such as [GFA tools](https://github.com/lh3/gfatools) and [Relate](https://myersgroup.github.io/relate/).
  * [SpOdgi](https://github.com/pangenome/spodgi) and [sapfhir](https://github.com/JervenBolleman/sapfhir) bridge the gap between genome graphs and knowledge graphs.

### Schedule

* March 10 (Sun)
  * Arrival in Okinawa, stay at Naha city
* March 11 (Mon)
  * 9:30-12:00 Bus to the venue
  * 13:00-19:00 Discussion on topics
* March 12-14 (Tue-Thr)
  * 9:00-19:00 Discussion, development, and analysis
* March 15 (Fri)
  * 9:00-12:00 Summary documents
  * 13:00-19:00 Wrap-up and future plans
* March 16 (Sat)
  * 9:30-12:00 Bus to the Naha airport

### Participants

International:

* Gos Micklem (University of Cambridge and DBCLS)
* Deepak Unni (Swiss Institute of Bioinformatics)
* Jerven Bolleman (Swiss Institute of Bioinformatics)
* Erik Garrison (University of Tennessee)
* Guillaume Bourque (McGill University and Kyoto University)
* Robert Hoehndorf (King Abdullah University of Science and Technology)
* Peter Heringer (Universität Tübingen)
* Alberto Labaga (Barcelona Supercomputing Center)
* :

Domestic:

* Toshiaki Katayama (BSI/DBCLS)
* Shuichi Kawashima (DBCLS)
* Yuki Moriya (DBCLS)
* Takatomo Fujisawa (DDBJ)
* Hikaru Nagazumi (Waseda University)
* Yuichi Shiraishi (NCC) 3/10-13 only
* Tazro Ohta (Chiba U/DBCLS) 3/12-16 only
* Soichi Ogishima (ToMMo) 3/12-15 only
* Mayumi Kamada (Kyoto University)
* Akio Nagano (PENQE)
* Naoko Takahashi (PENQE)
* Daisuke Satoh (KMNHS)
* :

### Organizer

* Toshiaki Katayama (DBCLS)

