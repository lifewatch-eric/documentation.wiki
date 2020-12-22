# EcoPortal Deployer for VocBench 3
***

> - [Introduction](#introduction)
> - [How to use](#howtouse)  
>   * [Data transformation](#datatransformation)
>   * [Warning](#warning)
>   * [Versioning](#versioning)
> - [Test Procedure](#testprocedure)
>   1. [Test prerequisite](#testprerequisite)
>   2. [Create a test project](#createtestproject)
>   3. [Export data](#createtestproject)
>   4. [Verification](#verification)
  
  

***

<a name="introduction"/>

# Introduction

The OntoPortal Deployer is a deployer1 for VocBench 32 that allows for making ontology submissions (specifically OWL ontologies or SKOS thesauri) to OntoPortal catalogs, which are based on the software originally
developed for BioPortal anditsRESTAPI.Theontologybeingtargetedshallalreadyexistonthecatalogandbe
already assigned an acronym, which will be used to identify the ontology in the configuration of the deployer. In
addition to a configuration for generic BioPortal catalogs, the deployer provides a dedicated configuration for
56 EcoPortal anditsnewmandatorymetadatabasedontheDataCiteMetadataSchema.
The OntoPortal Deployer can be used in an export configuration whose target is a triple store: the OntoPortal Deployer directly consumes the RDF data being exported, without requiring that they are serialized beforehand into a byte sequence conforming to some format. Indeed, the serialization occurs internally as part of the implementation of the submission protocol. This makes a OntoPortal catalogs alike a triple store destination that accepts RDF data, differently from other destinations – say an FTP server – that accept, instead, some byte sequence (and thus require a reformatting exporter to serialize the RDF data).
The OntoPortal Deployer was added to VocBench in the release 8.0, while the version discussed in this document will make their way in the upcoming 9.0 release.

<a name="howtouse"/>

# How to use

