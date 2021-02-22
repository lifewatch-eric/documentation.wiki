***
> - [Creating and Editing Semantic Resource in VocBench](#createupdatevocbench)
> - [EcoPortal Deployer for VocBench 3](#ecoportaldeployervb)
>    - [Introduction](#introduction)
>    - [How to use](#howtouse)  
>      * [Basic usage](#basicusage)
>      * [Data transformation](#datatransformation)
>      * [Warning](#warning)
>      * [Versioning](#versioning)
>    - [Test Procedure](#testprocedure)
>      1. [Test prerequisite](#testprerequisite)
>      2. [Create a test project](#createtestproject)
>      3. [Export data](#exportdata)
>      4. [Verification](#verification)
> - [SKOS Support](#skossupport)
>    - [Support for SKOS vocabularies in EcoPortal](#supportskosecoportal)
>      * [Required SKOS constructs](#skosconstructs)
>      * [Hierarchy in SKOS vocabularies](#skoshierarchy)
>      * [Metrics data for SKOS vocabularies](#skosmetrics)
>      * [SKOS-XL](#skosxl)
>      * [SKOS mapping properties](#skosmapping)
>    - [Example of valid SKOS](#examplevalidskos)
>      * [Example header](#exampleheader)
>      * [Example semantic resource description](#exampledescrption)
>      * [Example term definitions](#exampledefinition)
>      * [Closing XML](#closingxml)
  
 
***
<a name="createupdatevocbench"/>

# Creating and Editing Semantic Resource in VocBench  

<a href="https://vocbench.lifewatchitaly.eu/vocbench3/" target="_blank">VocBench EcoPortal</a> is an active service on the EcoPortal platform that allows you to edit and publish specific semantic resources in the ecological domain. To create a new project in VocBench EcoPortal you have two possibilities:
  1. If you are not registered you have to do it at the following [link](https://vocbench.lifewatchitaly.eu/vocbench3/#/Registration/0). 
     After filling in some personal data, and if you already have a semantic resource published in EcoPortal, insert into “Existing semantic resource?” the full name and acronym, e.g., [Fish Traits Thesaurus (FISHTRAITS)](http://ecoportal.lifewatchitaly.eu/ontologies/FISHTRAITS). By default, the last version on EcoPortal is loaded, otherwise you have to specify the version from which to start editing in VocBench. NOTE: to request editing of an EcoPortal semantic resource, you must be the owner of that resource.
Otherwise, in order to  create a new semantic resource, you have to specify: 
       - **New semantic resource**: the name of the project, e.g., Fish Traits Thesaurus. NOTE: it is suggested to specify the full name that will be used in EcoPortal;
       - **BaseURI**: the URL necessary for the creation of a project;
       - **Model**: the model of the new project which can be [OWL](https://www.w3.org/TR/owl-features/) or [SKOS](https://www.w3.org/TR/skos-reference/). NOTE: To understand the support of the SKOS model in EcoPortal we recommend reading the following [section](#skossupport). 

  2. If you are already registered, click on the "Request Project" button in the [Home Page](https://vocbench.lifewatchitaly.eu/vocbench3/#/Home) and fill in the form as specified above.
After this, the administrator will create a new project assigning you the role of [Project Manager](http://vocbench.uniroma2.it/doc/user/roles_adm.jsf). The administrator will specify all technical details needed for the creation of the new project, e.g., lexicalisation, history, validation and blacklisting and the type of the repository access, whch is a remote triple store like GraphDB store.  
Then in the list of projects, there should be a new item for the (empty) project. The open folder indicates that the project is open, but it may be necessary to click on the radio button on the left to access the project.




<p align="justify">At this moment <a href="https://vocbench.lifewatchitaly.eu/vocbench3/" target="_blank">VocBench EcoPortal</a> is an active service on the EcoPortal platform that allows you to edit and publish specific semantic resources of ecological domain. For this reason the user does not have the possibility to create their own semantic resources without the approval of the administration. The creation of a project in VocBench EcoPortal is the responsibility of the administration which, once the project has been created, assigns the role of <a href="http://vocbench.uniroma2.it/doc/user/roles_adm.jsf" target="_blank">Project Manager</a> to the user who has requested it.
<br/>
To request the creation of a project in <b>VocBench EcoPortal</b> the user has two possibilities:
</p>

<div align="justify">
<ul>
<li>If the user wants to use VocBench EcoPortal for the first time he must register at the following <a href="https://vocbench.lifewatchitaly.eu/vocbench3/#/Registration/0" target="_blank">link</a>. When filling in the form, the user, in addition to reporting some personal data, must specify the following fields:
<ul>
<li><b>Existing semantic resource?</b>: in this field the <b>name</b> and <b>acronym</b> of the semantic resource published in <b>EcoPortal</b> must be reported. E.g. <a href="http://ecoportal.lifewatchitaly.eu/ontologies/FISHTRAITS" target="_blank">Fish Traits Thesaurus (FISHTRAITS)</a>. By default the last submission in EcoPortal is loaded, otherwise specify the version from which to start editing in VocBench. <br/><b>NOTE</b>: to request editing of an EcoPortal semantic resource, you must be the <a href="https://github.com/lifewatch-eric/documentation/wiki/Publishing-Semantic-Resources#submitting-a-semantic-resource" target="_blank">owner of that resource</a>.</li>
<li><b>New semantic resource?</b>: if instead you want to create a new project that will be deployed in EcoPortal, the user must fill in this field by entering the name of the project that will be created by the administrator. E.g. FISHTRAITS. <br/><b>NOTE</b>: in this case it is advisable to specify the <b>name</b> that will be used in EcoPortal as the name of the project.</li>
<li><b>BaseURI</b>: the user fills in this field if he has fill in the "New semantic resource" field as it is necessary to specify it for the creation of a project. If instead the "Existing semantic resource" field has been filled in, the user does not need to specify it.</li>
<li><b>Model</b>: in this field the user enters the model of the new project which can be <a href="https://www.w3.org/TR/owl-features/" target"_blank">OWL</a> or <a href="https://www.w3.org/TR/skos-reference/" target"_blank">SKOS</a>. <br/><b>NOTE</b>: To understand the support of the SKOS model in EcoPortal we recommend reading the following <a href="#skossupport">section</a>.
</li>
</ul>
<img src="https://github.com/lifewatch-eric/documentation/blob/main/assets/img/VocBench/registration-VocBench.png" alt="registration-VocBench-Form"/>
</li>
</div>

If the user is already registered in VocBench EcoPortal and wants to request a new project, it is possible to fill in the form on the [HomePage](https://vocbench.lifewatchitaly.eu/vocbench3/#/Home) by pressing the "Request Project" button. VocBench EcoPortal at this time not supporting any communication between user and administration, the sending of the completed form will be carried out by your PC default Email client with a preformatted email.

![requestProject](https://github.com/lifewatch-eric/documentation/blob/main/assets/img/VocBench/requestProject.png)
 

 
Projects in VocBench created by the administrator for users have the following default settings:  

![createProjectConf](https://github.com/lifewatch-eric/documentation/blob/main/assets/img/VocBench/createProject.png)  

  - **Project Name**: the name of the project chosen by the user.Any name which can be stored as a folder in the file system is a valid project name. There cannot be projects with the same name.
  - **BaseURI**: any valid ontology URI is accepted. If the uri ends with no trailing # nor /, the default namespace will end with a #. If the URI ends with /, the default namespace will be the same as the baseuri.
  - **Model**: it can be RDFS, OWL, SKOS depending on the model (RDFS and OWL for ontologies, SKOS for thesauri)
  - **Lexicalization**:it can be RDFS, SKOS, SKOS-XL([not supported by EcoPortal](#skos-xl)) depending on the lexicalization model you want to adopt for your data.
  - **History & Validation & Blacklisting**: track-change mechanism working at triple-level (see [link](http://vocbench.uniroma2.it/doc/user/history_and_validation.jsf))
  - **Repository Access**:
    - **CreateRemote**:creates a repository on a remote triple store. Currently there are configurable settings for RDF4J and GraphDB stores.
    - **Configuration**: [GraphDB Free](https://graphdb.ontotext.com/documentation/free/) is a highly efficient and robust graph database with RDF and SPARQL support.

  

> To understand in detail the different aspects of the user experience on VocBench, we recommend reading at the following [link](http://vocbench.uniroma2.it/doc/user/).


<a name="ecoportaldeployervb"/>

# EcoPortal Deployer for VocBench 3

<a name="introduction"/>

 * ## Introduction

   The OntoPortal Deployer is a [**deployer**](http://semanticturkey.uniroma2.it/doc/sys/deployer.jsf) for [VocBench 3](http://vocbench.uniroma2.it/) that allows for making semantic resource submissions (specifically OWL ontologies or SKOS thesauri) to OntoPortal catalogs, which are based on the software originally developed for BioPortal and its [RESTAPI](http://data.bioontology.org/documentation). The semantic resource being targeted shall already exist on the catalog and be already assigned an acronym, which will be used to identify the semantic resource in the configuration of the deployer. In addition to a configuration for generic [BioPortal](https://bioportal.bioontology.org/) catalogs, the deployer provides a dedicated configuration for [EcoPortal](http://ecoportal.lifewatchitaly.eu/) and its new mandatory metadata based on the [Data Cite Metadata Schema](https://doi.org/10.14454/7xq3-zf69).
The **OntoPortal Deployer** can be used in an **export configuration** whose target is a **triple store**: the **OntoPortal Deployer** directly consumes the RDF data being exported, without requiring that they are serialized beforehand into a byte sequence conforming to some format. Indeed, the serialization occurs internally as part of the implementation of the submission protocol. This makes a OntoPortal catalogs alike a triple store destination that accepts RDF data, differently from other destinations – say an FTP server – that accept, instead, some byte sequence (and thus require a **reformatting exporter** to serialize the RDF data).
The **OntoPortal Deployer** was added to VocBench in the release 8.0, while the version discussed in this document will make their way in the upcoming 9.0 release.

<a name="howtouse"/>

  * ## How to use
    The **OntoPortal Deployer** can be used when exporting data after selecting the [**Export Data**](http://vocbench.uniroma2.it/doc/user/global_data_management.jsf#export_data) item under the **Global Data Management** menu (in the top right corner of the user interface of VocBench 3).

    ![howtouse.png](https://github.com/lifewatch-eric/documentation/blob/main/assets/img/EcoportalDeployer/howtouse.png)

      <a name="basicusage"/>

      * ### Basic usage

        The **export data** panel makes it possible to define complex **export configurations**. The panel consists of three sections:
          - **Graphs to export**: this section allows to select which named graphs will be exported. The default selection just contains the graph named after the project base URI, which contains the data being edited.
          - **Export transformations**: this section allows for configuring a sequence of [**RDF Transformers**](http://semanticturkey.uniroma2.it/doc/sys/rdf_transformer.jsf), which can be used to manipulate the data being exported (e.g. filter out triples, add triples, replace triples, etc.)
          - **Deployment**: this section allows to configure the destination of the data being exported and, optionally, transformed. The dropdown menu within the section heading should be used to choose whether the data will be saved to a file, exported to a triple store, or sent to a custom destination. As already discussed, the target of the **OntoPortal Deployer** is considered a triple store.

        ![globaldatamanagement.png](https://github.com/lifewatch-eric/documentation/blob/main/assets/img/EcoportalDeployer/globaldatamanagement.png)

        The dropdown list near the **Configure** button enables to select a different configuration for the **OntoPortal Deployer**, as depicted in the figure below.

        ![deployment.png](https://github.com/lifewatch-eric/documentation/blob/main/assets/img/EcoportalDeployer/deployment.png)

        Select the item labeled **EcoPortal** to enable the specific characteristics of the deployer (e.g. additional configuration parameters) dedicated to EcoPortal.

        The **warning sign** on the right of the widget associated with the **OntoPortal Deployer** indicates the necessity of further configuration. A click on the **Configure** button reveals a dialog for editing the chosen configuration. Hereafter, we assume the use of the configuration for EcoPortal, which consists of several fields:

          - **API Base URL**: The base URL of the OntoPortal REST API. If this parameter is omitted, then the deployer defaults to the official base URL of EcoPortal: http://ecoportal.lifewatchitaly.eu:8080/.
          - **API key (mandatory)**: the API key that will be used to authorize the semantic resource submission. A user’s API key can be found in the user’s account page.
          - **Acronym (mandatory)**: the acronym that identifies the semantic resource for which the submission is being made.
          - **Description**: a textual description of the semantic resource.
          - **Version**:  the version of the semantic resource.
          - **Format (mandatory)**: the format of the v (either OWL or SKOS).
          - **Status (mandatory)**: the status of the semantic resource (either `alpha, beta, production, retired`).
          - **Release Date (mandatory)**:  the release date of the semantic resource, formatted as `yyyy-mm-dd`.
          - **Contacts (mandatory)**: at least one contact for the semantic resource. Additional contacts can be added by clicking on the plus button on right. Each contact shall be formatted as **name (email)**, such as Mario Bianchi (mario.bianchi@example.org).
          - **Homepage**: the address of the main web page of the semantic resource.
          - **Documentation**: the address of a web page providing documentation for the semantic resource.
          - **Publications (mandatory)**: the address of a web page listing publications for the semantic resource.
          - **Creators (mandatory)**: The main researchers involved in producing the data, or the authors of the publication, in priority order. It is required at least one creator.
          - **Titles (mandatory)**: At least one name or title by which the resource is known.
          - **Publisher (mandatory)**: The name of the entity that holds, archives, publishes prints, distributes, releases, issues, or produces the resource.
          - **Publication year (mandatory)**: The year when the data was or will be made publicly available.
          - **Resource type (mandatory)**: A description of the resource. The format is open, but the preferred format is
a single term of some detail.
          - **Resource type general(mandatory)**: The general type of resource.

        ![ecoportalmetadata.png](https://github.com/lifewatch-eric/documentation/blob/main/assets/img/EcoportalDeployer/ecoportalmetadata.png)

        The fields marked with an **asterisk (*) are mandatory**; all other fields are, instead, optional.
Once the deployer has been configured, it is possible to click on the **Submit** button on the bottom of the **Export Data** panel to do the actual export, and thus make the semantic resource submission.

      <a name="datatransformation"/>

      * ### Data transformation
        The submitted semantic resource must conform to any constraint imposed by EcoPortal. Concerning SKOS, the [documentation](#skossupport) requires (among other requirements):

          - The use of the property `skos:hasTopConcept`.
          - The use of plain (no- reified) **SKOS labels**.

        The first requirement is not met by VocBench by default (since it uses the inverse property `skos:isTopConceptOf`): however, an **RDFTransformer** can be used to add the triple expressing the relationship in the opposite direction. The second requirement can be met by using **SKOS** as lexicalization model. If a project uses **SKOS-XL**, it can be used a dedicated **RDFTrasformer** to generate the plain labels from the reified ones.

      <a name="warning"/>

      * ### Warning
        The semantic resource submission may not immediately appear on the OntoPortal web application in the list of the semantic resource submissions.

      <a name="versioning"/>

      * ### Versioning
        [Versioning](http://vocbench.uniroma2.it/doc/user/global_data_management.jsf#versioning) is another item in the **Global Data Management** menu that allows for saving a snapshot of the data being edited.

        ![versioning.png](https://github.com/lifewatch-eric/documentation/blob/main/assets/img/EcoportalDeployer/versioning.png)

        The suggestion is not to export the **CURRENT** version that denotes the continually evolving data being edited in a project. Indeed, any submission should be done through the following procedure:

          - create a **dump** of the data and assign it a version identifier,
          - temporarily **switch** to the dumped data
          - make the submission using the already described export procedure: the field **version** in the configuration
of the **OntoPortal Deployer** should match the version identifier of the data dump

<a name="testprocedure"/>

  * ## Test Procedure

      <a name="testprerequisite"/>

      * ### Test prerequisite

          - A VocBench instance up and running
          - The following steps will be executed by the **administrator**. Alternatively, the **administrator** could create the test project and then the **project manager** could populate it and make the test submission.

          - An account on EcoPortal (the associated [**API key**](./../Developer#apikey) will be used in the configuration of the **OntoPortal Deployer**)
          - A private semantic resource that will be the target of the submissions (its acronym will be used in the configuration of the **OntoPortal Deployer**)

      <a name="createtestproject"/>

      * ### Create a test project
        In the **Projects** tab, click on the **Create button**.

        ![createtestproject.png](https://github.com/lifewatch-eric/documentation/blob/main/assets/img/EcoportalDeployer/test/createtestproject.png)

        In the create project panel, specify the following configuration:
        
          - Project name: **TestThes**
          - Base URI: `http://example.org/`
          - Model: **SKOS**
          - Lexicalization Model: **SKOS**

        Leaving the rest of the configuration to the default value, click on the **Create** button.

        ![configurationproject.png](https://github.com/lifewatch-eric/documentation/blob/main/assets/img/EcoportalDeployer/test/configurationproject.png)

        The project should be created in a few instants. Then in the list of projects, there should be a new item for the (empty) project. The open folder indicates that the project is open, but it may be necessary to click on the radio button on the left to access the project.
       
        ![openproject.png](https://github.com/lifewatch-eric/documentation/blob/main/assets/img/EcoportalDeployer/test/openproject.png)

        Subsequent steps require moving to the **Data** tab for editing and then exporting the data.  
        In the **Scheme** tab, click on the create button to create a new `skos:ConceptScheme` ( []* ):
       
        ![schemetab.png](https://github.com/lifewatch-eric/documentation/blob/main/assets/img/EcoportalDeployer/test/schemetab.png)

        In the creation dialog, specify as label for the concept scheme being created “continents” in English and then click on the **Ok** button.
       
        ![newconceptscheme.png](https://github.com/lifewatch-eric/documentation/blob/main/assets/img/EcoportalDeployer/test/createconceptscheme.png)

        Then select the newly created scheme:

        ![selectconceptscheme](https://github.com/lifewatch-eric/documentation/blob/main/assets/img/EcoportalDeployer/test/selectscheme.png)

        In the **Concept** tab, click on the create button to create a new skos:Concept ( ()* ):
        
        ![concepttab.png](https://github.com/lifewatch-eric/documentation/blob/main/assets/img/EcoportalDeployer/test/concepttab.png)

        In the creation dialog, specify as label for the concept being created “Africa” in English and then click on the **Ok** button.
        
        ![createconcept.png](https://github.com/lifewatch-eric/documentation/blob/main/assets/img/EcoportalDeployer/test/createconcept.png)

        Do the same to create the following concepts:
 
          - America
          - Asia
          - Europe
          - Oceania

        At the end, the concept tree should contain a flat list of the five continents.

        ![listconcept.png](https://github.com/lifewatch-eric/documentation/blob/main/assets/img/EcoportalDeployer/test/listconcept.png)

      <a name="exportdata"/>

      * ### Export data
        Under the **Global Data Menu** (top right corner of the user interface), select the menu item **Export Data**.

        In the **Export Data** panel, select as deployment option **Deploy** to a triple store and then the **OntoPortal Deployer**, using the **EcoPortal** configuration.   

        ![testdeployment.png](https://github.com/lifewatch-eric/documentation/blob/main/assets/img/EcoportalDeployer/test/testdeployment.png)

        Configure the **OntoPortal Deployer** with the following parameters:
          - **API Base URL**: **default** if selected as **OntoPortal Deploy - EcoPortal**: **http://ecoportal.lifewatchitaly.eu:8080/** 
          - **API key (mandatory)**: [**your API key**](./../Developer#apikey)
          - **Acronym (mandatory)**: the acronym of your ontology on EcoPortal (E.g.: [FISHTRAITS](http://ecoportal.lifewatchitaly.eu/ontologies/FISHTRAITS))
          - **Description**: A test thesaurus to experiment with EcoPortal
          - **Version**:  (recommended E.g.: 202017 - `yyyymmdd`)
          - **Format (mandatory)**: SKOS
          - **Status (mandatory)**: alpha
          - **Release Date (mandatory)**:  2020-11-16 (`yyyy-mm-dd`).
          - **Contacts (mandatory)**:
              - Mario Bianchi (mario.bianchi@example.org)
              - Mario Rossi (mario.rossi@example.org)
          - **Homepage**: `http://example.org/testhes/homepage`
          - **Documentation**: `http://example.org/testhes/documentation`
          - **Publications (mandatory)**: `http://example.org/testhes/publications`
          - **Creators (mandatory)**:
              - Mario Bianchi
              - Mario Rossi
          - **Titles (mandatory)**:
              - Title: Test thesaurus  
                Language: en-US (the language can be edited by clicking on the flag icon near each title)  
                Title type: Other
              - Title: Tesauro di prova  
                Language: it  
                Title type: TranslatedTitle
          - **Publisher (mandatory)**: LifeWatch ERIC
          - **Publication year (mandatory)**: 2020
          - **Resource type (mandatory)**: Thesaurus
          - **Resource type general(mandatory)**: Other

        ![testecoportalmetadata.png](https://github.com/lifewatch-eric/documentation/blob/main/assets/img/EcoportalDeployer/test/testecoportalmetadata.png)

        The language tag of the titles can be chosen from a dialog containing the system languages:

        ![valuelanguage.png](https://github.com/lifewatch-eric/documentation/blob/main/assets/img/EcoportalDeployer/test/valuelanguage.png)

        The field **Resource type** is an open enumeration, in the sense that the system provides a few suggested values, while the user is free to enter whatever string. The suggestions are shown inside a dropdown (or drop-up) list when types. Depending on the browser its possible to open this list without typing:

          - By double clicking on the field in Firefox
          - With a single click on the field in Chrome

        The submitted [SKOS data](#skossupport) must use the property `skos:hasTopConcept` to relate a concept scheme to the roots of the concept tree. Unfortunately, VocBench 3 only uses its inverse property (`skos:topConceptOf`) to relate a concept to the schemes of which it is a top concept thereof.

        It is possible to circumvent this problem by adding and **RDFTransformer** that generates the **inverse triple** on the fly during the export procedure.
        On the section **Export transformations**, click on the plus button and then select the **SPARQL RDF Transformer**.

        ![exporttransformation.png](https://github.com/lifewatch-eric/documentation/blob/main/assets/img/EcoportalDeployer/test/exporttransformation.png)

        Click on the **Configure** button and specify the following filter in the configuration dialog:
        
        >`INSERT {  `  
`?s <http://www.w3.org/2004/02/skos/core#hasTopConcept> ?c  `  
  `}WHERE {`  
   `?c <http://www.w3.org/2004/02/skos/core#topConceptOf> ?s `  
   `}`

        ![configurationSPRQLupdate.png](https://github.com/lifewatch-eric/documentation/blob/main/assets/img/EcoportalDeployer/test/configurationSPRQLupdate.png)

        (note that the **filter** field can be enlarged by dragging the grabber on the bottom right corner of the text area). Click on the **Submit** button on the bottom of the **Export Data** panel to create the submission to **EcoPortal**. After a
while you should receive a confirmation message.

        ![exportdata.png](https://github.com/lifewatch-eric/documentation/blob/main/assets/img/EcoportalDeployer/test/exportdata.png)

      <a name="verification"/>

      * ### Verification
        [Log in into EcoPortal](https://github.com/lifewatch-eric/documentation/wiki/EcoTools#loginecoportal) and open the page of your target semantic resource.

        ![verification.png](https://github.com/lifewatch-eric/documentation/blob/main/assets/img/EcoportalDeployer/test/verification.png)

        Submissions are handled asynchronously: at first, we might see that the submission is just Uploaded, but subsequently we should see that it is marked with `Parsed`, `Indexed`, `Metrics` and `Annotator`.

        In some circumstances, the new submission may not be visible at all just inside the web page. In this case, we can verify that EcoPortal has received the submission by fetching the submissions using the **REST API**.

        To do so it is possible to several tools, including the [Postman app](https://www.postman.com/downloads/).

        Click on the plus button in the tab set on the right of the window to open a new tab for the request.

        ![postmanrequest.png](https://github.com/lifewatch-eric/documentation/blob/main/assets/img/EcoportalDeployer/test/postmanrequest.png)

        In the text field on the top write the following address: http://ecoportal.lifewatchitaly.eu:8080/ontologies/TESTTHES/submissions
(replace the ontology acronym – **TESTTHES** – with your own - ontologies/**ACRONYM**/submissions)

        Then click on the inner tab labelled **Headers**, and add a header:

          - **Key**: Authorization
          - **Value**: apikey token=xxxxxxxx-xxxx-xxxx-xxxxxxxxxxx

         Where the part underlined in green should be replaced with your own **API key (the same used inside VocBench)**. Then press the **Send** button, to do the actual request.  
         In the retuned **JSON** response, you should find an object describing the submission just done (note the name and email of the contacts).

       
        ![postmanresponse.png](https://github.com/lifewatch-eric/documentation/blob/main/assets/img/EcoportalDeployer/test/postmanresponse.png)

        The contacts are returned in an arbitrary order, which may not match the one used in the [original request]( https://mailman.stanford.edu/pipermail/bioontology-support/2020-November/012122.html).


<a name="skossupport"/>

# SKOS Support

<a name="supportskosecoportal"/>

- ## Support for SKOS vocabularies in EcoPortal
   EcoPortal is a web-based portal for accessing and sharing semantic resources. The application accepts semantic resource submissions in OWL and OBO format, and SKOS vocabularies that contain particular constructs. This wiki page documents the minimum set of SKOS constructs that must be present in a SKOS vocabulary for EcoPortal to accept and handle the submission properly. Please note that the SKOS constructs described here are handled only for vocabularies that are identified as SKOS when they are submitted to EcooPortal. Vocabularies submitted as OWL or OBO formats are not examined for SKOS constructs.

   <a name="skosconstructs"/>

   * ### Required SKOS constructs
     - **skos:Concept**: Concepts are the fundamental elements of **SKOS** vocabularies and are asserted using the `skos:Concept` class, e.g.:

       > `<http://www.example.com/animals> rdf:type skos:Concept` 
 
       In **SKOS vocabularies**, EcoPortal only treats the **SKOS** concept assertions as concepts to be displayed. If the vocabulary contains other assertions about other types of concepts, EcoPortal will not treat these as concepts in any of its displays or features.

       See the **W3C**'s **SKOS** System Primer and **SKOS Reference** for concept documentation and examples:
    
       - https://www.w3.org/TR/2009/NOTE-skos-primer-20090818/#secconcept
       - https://www.w3.org/TR/skos-reference/#concepts               

       **Note**:
       >  Some **OWL** ontologies declare the **SKOS** namespace to facilitate minimal use of SKOS constructs for things like labels (e.g., `skos:prefLabel`, `skos:altLabel`) or mappings (e.g., `skos:exactMatch`, `skos:broaderMatch`). In these cases, the proper format for new ontology submissions is **OWL**, not **SKOS**.  

     - **skos:ConceptScheme & skos:hasTopConcept**: For every semantic resource entry in EcoPortal, the application provides a tabbed interface with various views of the semantic resource data, e.g., a "**Classes**" tab with a tree structure to graphically depict the hierarchical collection of semantic resource classes.

       In the case of SKOS vocabularies, EcoPortal determines which concepts to display as roots in the concept tree by querying vocabulary content for occurrences of `skos:hasTopConcept` property assertions. Top concepts are the most general concepts contained in **SKOS** concept schemes (an aggregation of one or more **SKOS concepts**).

       The following example, taken from the **SKOS** System Primer, shows how to define a concept scheme and link it to the most general concepts it contains:

       > `@prefix skos: <http://www.w3.org/2004/02/skos/core#> .`  
          `@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .`  
          `@prefix ex: <http://www.example.com/> .`  
       >  
       >  `ex:animalThesaurus rdf:type skos:ConceptScheme;`  
          `skos:hasTopConcept ex:mammals;`  
          `skos:hasTopConcept ex:fish.`    

       **SKOS vocabularies** submitted to EcoPortal must contain a minimum of one concept scheme and top concept assertion. See the the **SKOS** System Primer and **SKOS** Reference for more documentation of concept schemes and top concepts:

    
       - https://www.w3.org/TR/2009/NOTE-skos-primer-20090818/#secscheme
       - https://www.w3.org/TR/skos-reference/#schemes  

       If your vocabulary declares more than one concept scheme, all of the top concepts will be aggregated and displayed as root level concepts. EcoPortal's user interface doesn't provide support for grouping top level concepts by concept scheme. It is recommended to declare a `owl:Ontology`, especially for metadata annotations.        


   <a name="skoshierarchy"/>

   * ### Hierarchy in SKOS vocabularies  

     The only semantic relationship in **SKOS** vocabularies that EcoPortal uses to construct and display concept hierarchies is the `skos:broader` property.  

       >  `ex:mammals rdf:type skos:Concept;`  
          `skos:prefLabel "mammals"@en;`  
          `skos:broader ex:animals.`  

      Other properties used to denote hierarchical relationships like `skos:narrower`, `skos:broaderTransitive`, and `skos:narrowerTranstive`, are ignored.    

   <a name="skosmetrics"/>

   * ### Metrics data for SKOS vocabularies  

     EcoPortal uses the [OWL API](https://owlcs.github.io/owlapi/) for parsing all ontology and vocabulary submissions, as well as for the calculation of metrics data. The [OWL API](https://owlcs.github.io/owlapi/) treats **SKOS vocabularies** as **RDF** files containing classes and instances. According to the **SKOS** Reference, concepts are instances of `owl:Class`, and thus are counted as instances (a.k.a. "individuals").

     When viewing [metrics tables](https://github.com/lifewatch-eric/documentation/wiki/EcoTools#semantic-resource-metrics-in-ecoportal) in the EcoPortal user interface, the value for the "**NUMBER OF INDIVIDUALS**" corresponds to the number of concepts in any given **SKOS vocabulary**.

     ![metrics_Fish_Traits_thesaurus in EcoPortal](https://github.com/lifewatch-eric/documentation/blob/main/assets/img/UISemanticResources/metrics_Fish_Traits_thesaurus.png)

   <a name="skosxl"/>

   * ### SKOS-XL  
     Currently EcoPortal offers no support for the **[SKOS eXtension for Labels (SKOS-XL)](https://www.w3.org/TR/skos-reference/#xl)**. A suggested workaround for **SKOS vocabularies** that make use of **SKOS-XL**, is to dump the value of labels (i.e., `skosxl:literalForm` of `skosxl:*Label instances`) into the corresponding `skos:*Label` property.
   

   <a name="skosmapping"/>

   * ### SKOS mapping properties  
     At this time, EcoPortal doesn't use **SKOS mapping properties**, i.e., `skos:*Match`, to populate the mapping repository. One-to-one mappings between **SKOS concepts** need to be uploaded separately via the EcoPortal REST API.


<a name="examplevalidskos"/>

- ## Example of valid SKOS  
  This example provides a simple illustration of the composition of a **SKOS** file that complies with the above constraints.

   <a name="exampleheader"/>

   * ### Example header  
     The header shown here defines a few typical namespaces that may be useful.  
     The last namespace is the one that defines this **SKOS vocabulary**. Ideally, the **IRI** defining the myskosid namespace is the resolvable location of the **SKOS ontology**.  

     <pre><code class="xml">
        &lt;xml version="1.0" encoding="UTF-8"?&gt;
        &lt;rdf:RDF
          xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#"
          xmlns:rdfs="http://www.w3.org/2000/01/rdf-schema#"
          xmlns:skos="http://www.w3.org/2004/02/skos/core#"
          xmlns:dct="http://purl.org/dc/terms/"
          xmlns:myskosid="https://example.org/ontologies/myskosontology/"
        &gt;
     </code></pre>

   <a name="exampledescrption"/>

   * ### Example semantic resource description  
     In the `rdf:type` item, this namespace is declared as the `ConceptScheme`. The `ConceptScheme` does not have to be the same as the namespace of the ontology.

     Other metadata is provided as an example of good practices in ontology metadata. The `dct:creator` does not have to be an **ORCID ID**, but a unique identifier is an ideal way of naming a creator (whether individual or organization).

     This semantic resource has only 2 concepts (to be defined below), hence only 2 `skos:hasTopConcept` declarations.  

     <pre><code class="xml">
        &lt;rdf:Description rdf:about="https://example.org/ontologies/myskosontology/"&gt;
          &lt;rdfs:label xml:lang="en"&gt;Example SKOS ontology for EcoPortal&lt;/rdfs:label&gt;
          &lt;rdf:type rdf:resource="http://www.w3.org/2004/02/skos/core#ConceptScheme"/&gt;
          &lt;rdfs:comment xml:lang="en"&gt;Example created to simplify understanding and creation of a SKOS vocab for EcoPortal&lt;/rdfs:comment&gt;
          &lt;dct:created rdf:datatype="http://www.w3.org/2001/XMLSchema#date"&gt;2020-09-16&lt;/dct:created&gt;
          &lt;dct:modified rdf:datatype="http://www.w3.org/2001/XMLSchema#date"&gt;2020-09-16&lt;/dct:modified&gt;
          &lt;dct:license rdf:resource="https://creativecommons.org/licenses/by/4.0/"/&gt;
          &lt;dct:creator rdf:resource="https://orcid.org/0000-0001-6875-5360"/&gt;
          &lt;skos:hasTopConcept rdf:resource="https://example.org/ontologies/myskosontology/fragmentid001"/&gt;
          &lt;skos:hasTopConcept rdf:resource="https://example.org/ontologies/myskosontology/fragmentid002"/&gt;
        &lt;/rdf:Description&gt;
     </code></pre>


   <a name="exampledefinition"/>

   * ### Example term definitions  
     This section shows the two concepts and a few typical annotations about those concepts. The first `rdf:Description` line of each group names the concept that is being defined in the indented lines following.

     The `rdf:Type` and `skos:prefLabel` are required annotation content for EcoPortal to work effectively. Other items are optional.

     The `skos:topConceptOf` is not strictly required for EcoPortal SKOS semantic resources, but provides useful contextualization if there is more than one `topConcept`.

     <pre><code class="xml">
        &lt;rdf:Description rdf:about="https://example.org/ontologies/myskosontology/fragmentid001""&gt;
          &lt;rdf:type rdf:resource="http://www.w3.org/2004/02/skos/core#Concept"/&gt;
          &lt;skos:prefLabel xml:lang="en"&gt;First concept&lt;/skos:prefLabel&gt;
          &lt;skos:definition xml:lang="en"&gt;The very first example provided as part of this semantic resource.&lt;/skos:definition&gt;
          &lt;skos:topConceptOf rdf:resource="https://example.org/ontologies/myskosontology/"/&gt;
        &lt;/rdf:Description&gt;
        &lt;rdf:Description rdf:about="https://example.org/ontologies/myskosontology/fragmentid002""&gt;
          &lt;rdf:type rdf:resource="http://www.w3.org/2004/02/skos/core#Concept"/&gt;
          &lt;skos:prefLabel xml:lang="en"&gt;Second concept&lt;/skos:prefLabel&gt;
          &lt;skos:definition xml:lang="en"&gt;The very first example provided as part of this semantic resource.&lt;/skos:definition&gt;
          &lt;skos:topConceptOf rdf:resource="https://example.org/ontologies/myskosontology/"/&gt;
        &lt;/rdf:Description&gt;
     </code></pre>

   <a name="closingxml"/>

   * ### Closing XML
     Needed for a complete, parseable RDF file!
     >  `</rdf:RDF>`

   