# EcoPortal Deployer for VocBench 3
***
> - [Create new semantic resource in VocBench](#createvocbench)
> - [Update a new resource in ecoportal with VocBench](#updatevocbench)
> - [EcoPortal Deployer for VocBench 3](#ecoportaldeployervb)
>    - [Introduction](#introduction)
>    - [How to use](#howtouse)  
>      * [Data transformation](#datatransformation)
>      * [Warning](#warning)
>      * [Versioning](#versioning)
>    - [Test Procedure](#testprocedure)
>      1. [Test prerequisite](#testprerequisite)
>      2. [Create a test project](#createtestproject)
>      3. [Export data](#createtestproject)
>      4. [Verification](#verification)
  
 
***
<a name="createvocbench"/>

# Create new semantic resource in VocBench

Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry's standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book. It has survived not only five centuries, but also the leap into electronic typesetting, remaining essentially unchanged. It was popularised in the 1960s with the release of Letraset sheets containing Lorem Ipsum passages, and more recently with desktop publishing software like Aldus PageMaker including versions of Lorem Ipsum.

<a name="updatevocbench"/>

# Update a new resource in ecoportal with VocBench

Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry's standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book. It has survived not only five centuries, but also the leap into electronic typesetting, remaining essentially unchanged. It was popularised in the 1960s with the release of Letraset sheets containing Lorem Ipsum passages, and more recently with desktop publishing software like Aldus PageMaker including versions of Lorem Ipsum.

<a name="ecoportaldeployervb"/>

# EcoPortal Deployer for VocBench 3

<a name="introduction"/>

 * ## Introduction

   The OntoPortal Deployer is a [**deployer**](http://semanticturkey.uniroma2.it/doc/sys/deployer.jsf) for [VocBench 3](http://vocbench.uniroma2.it/) that allows for making ontology submissions (specifically OWL ontologies or SKOS thesauri) to OntoPortal catalogs, which are based on the software originally
developed for BioPortal and its [RESTAPI](http://data.bioontology.org/documentation). The ontology being targeted shall already exist on the catalog and be already assigned an acronym, which will be used to identify the ontology in the configuration of the deployer. In addition to a configuration for generic [BioPortal](https://bioportal.bioontology.org/) catalogs, the deployer provides a dedicated configuration for [EcoPortal](http://ecoportal.lifewatchitaly.eu/) and its new mandatory metadata based on the [Data Cite Metadata Schema](https://doi.org/10.14454/7xq3-zf69).
The **OntoPortal Deployer** can be used in an **export configuration** whose target is a **triple store**: the **OntoPortal Deployer** directly consumes the RDF data being exported, without requiring that they are serialized beforehand into a byte sequence conforming to some format. Indeed, the serialization occurs internally as part of the implementation of the submission protocol. This makes a OntoPortal catalogs alike a triple store destination that accepts RDF data, differently from other destinations – say an FTP server – that accept, instead, some byte sequence (and thus require a **reformatting exporter** to serialize the RDF data).
The **OntoPortal Deployer** was added to VocBench in the release 8.0, while the version discussed in this document will make their way in the upcoming 9.0 release.

<a name="howtouse"/>

  * ## How to use
   The **OntoPortal Deployer** can be used when exporting data after selecting the [**Export Data**](http://vocbench.uniroma2.it/doc/user/global_data_management.jsf#export_data) item under the **Global Data Management** menu (in the top right corner of the user interface of VocBench 3).

