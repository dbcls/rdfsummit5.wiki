Welcome to the rdfsummit5 wiki!

## Summary

* Dates: March 10-16, 2024
* Venue & Accommodation: [Okuma resort](https://okumaresort.com/) in Okinawa
* Host: Database Center for Life Science ([DBCLS](http://dbcls.rois.ac.jp))

## Results

* [Discussion notes](to be prepared)
* [Wrap up slides](to be prepared)

## Objectives

TL;DR The objective of this meeting is to consolidate knowledge graphs and genome graphs in a modern way for data sciences.

The international [BioHackathon](http://biohackathon.org/) community has been collaborating for years on producing quality knowledge graphs in life sciences. These are interconnected by links, typed with ontologies, and modeled for capturing complex data structures precisely. However, it is still hard for end-users to make queries and obtain integrated results. To make this situation better, we can consider introducing several concepts, such as JSON-LD for utilizing JSON ecosystem like OpenSearch to retrieve an entire entry efficiently, and an upper-level layer of models from Biolink for aggregating data within the same category. This will help data scientists and application developers combine heterogeneous data for analyses and services. At the same time, so many complete genomes are already assembled and we are ready to build and interpret pangenome. To reveal the biological mechanisms from genotypes and phenotypes, multi-omics data integration is crucial.

* Resource layer
  * [RDF-portal](https://rdfportal.org/) Hosts knowledge graphs directly reflecting data structures of the original databases
  * [RDF-config](https://github.com/dbcls/rdf-config/) YAML-based tool that automatically generates queries, validators, and visualizations, also configures GraphQL endpoint with [Grasp](https://github.com/dbcls/grasp)
* Model layer
  * [Biolink](https://biolink.github.io/biolink-model/categories.html) Upper-level biological concepts with ontologies to be mapped from knowledge graphs
  * [LinkML](https://linkml.io/) YAML-based tool that describes upper-level models and provides generators for other schemas
* Application layer
  * [InterMine](http://intermine.org/) Provides a generic framework and query user interfaces for integrated data models
  * [Pangenome](https://humanpangenome.org/) Reference genome graphs and toolkits such as [vg](https://github.com/vgteam/vg), [pggb](https://github.com/pangenome/pggb), [minigraph](https://github.com/lh3/minigraph), and [cactas](https://github.com/ComparativeGenomicsToolkit/cactus) with analysis tools such as [GFA tools](https://github.com/lh3/gfatools) and [Relate](https://myersgroup.github.io/relate/)
  * [SpOdgi](https://github.com/pangenome/spodgi) and [sapfhir](https://github.com/JervenBolleman/sapfhir) combines genome graphs with knowledge graphs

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

(To be confirmed)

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
* Tazro Ohta (DBCLS)
* Yuki Moriya (DBCLS)
* Takatomo Fujisawa (DDBJ)
* Masashi Yokochi (PDBj)
* Soichi Ogishima (ToMMo)
* Mayumi Kamada (Kyoto University)
* Akio Nagano (PENQE)
* Naoko Takahashi (PENQE)
* :

### Organizer

* Toshiaki Katayama (DBCLS)

