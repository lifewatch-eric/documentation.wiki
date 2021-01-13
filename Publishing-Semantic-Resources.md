This page describes how to publish Semantic Resources within EcoPortal:


> - [How to publish?](#how)  
>   * [Submitting a Semantic Resource](#submitresource)  
>     * [Metadata](#metadata)  
>       * [BioPortal Metadata](#bioportalmetadata)  
>         1. [Requirements](#requirements)  
>         2. [Architecture](#architecture)  
>       * [EcoPortal Metadata](#ecoportalmetadata)  
>   * [Updating existing Semantic Resource](#updateresource)  
>   * [Updating Metadata for your submission](#updatemetadata)   
>   * [Update Semantic Resource settings](#updatesettings)

***

<a name="how"/>

# How to publish?


<a name="submitresource"/>

* ## Submitting a Semantic Resource 
   If you haven’t already signed up for an account at the EcoPortal website, you’ll need to do that first:
    - Login EcoPortal: [link](http://ecoportal.lifewatchitaly.eu/login?redirect=http%3A%2F%2Fecoportal.lifewatchitaly.eu%2F)
    - Registration EcoPortal: [link](http://ecoportal.lifewatchitaly.eu/accounts/new)  
   
   Once you have an account and are logged in, navigate to the Browse page:
    - http://ecoportal.lifewatchitaly.eu/ontologies

   … and click the "[Submit New Ontology](http://ecoportal.lifewatchitaly.eu/ontologies/new)" button.  
   In the resulting form, you’ll be asked to fill out some [metadata](#ecoportalmetadata) about your semantic resource, e.g., name, acronym, etc. If you do not want the public to see your semantic resource, you can specify it as private, then indicate what accounts should have access to it.

   Once you’ve filled out the form, click the "Create ontology" button. This will create the semantic resource summary page for your semantic resource. Note that so far you are only describing the semantic resource in general terms, not submitting a specific file.

  Finally on the summary page, you can click the "Add submission” link. This new submission form is where you’ll be able to specify your semantic resource file, as well as things like the description of this update, the version number, and so on.

  Once you have created the semantic resource submission, usually right away you can access its basic information and possibly its classes, if there are not too many of them. More detailed indexing takes place asynchronously, often scheduled at night. All of that should be finished by the next day (Pacific Time); if not, send an email to the support list.


  <a name="metadata"/>

  * ## Metadata
    This document outlines the design of the metadata representation in EcoPortal. The metadata includes the description of the semantic resource themselves (and their versions), mappings, reviews, marginal notes, projects, and users. The document describes the requirements for metadata presentation, the architecture and the details of implementing this architecture and accessing it in EcoPortal.  
    > Note: The metadata used by EcoPortal are the BioPortal and custom metadata used exclusively by EcoPortal. Below they are divided into two different sub-sections.

  <a name="bioportalmetadata"/>

  * ## BioPortal Metadata
    We plan to upload the **BioPortal Metadata ontology**, which represents all the types of metadata and their features, to EcoPortal.

    1. ### Requirements
       We discuss two types of requirements for handling metadata in EcoPortal:
         - the **functional requirements** are the set of calls from the user-interface (and web services) that metadata must support;
         - the **architectural requirements** address the structure and evolution of metadata.  

       **Functional requirements** include support for all the current functionality for the metadata use in EcoPortal and the future use that we are envisioning in various scenarios and use cases. Specific details on functional requirements are outlined here. The following are the architectural requirements:
        
         - Represent metadata as semantic resource instances
         - Download metadata (and its various subsets) in RDF
         - Be able to update the metadata semantic resources “on the fly”
         - Incremental updates, such as adding new properties, should be a simple “swap” of the metadata schema (the metadata semantic resource), without having to change any of the instances
         - Be flexible about which properties show up on the semantic resource metadata page and on the columns in the table on the “**Browse**” page (The metadata semantic resource itself will define the set of these metadata features. Thus, other groups that wish to install EcoPortal locally will need to customize only the metadata semantic resource in order to custom-tailor their installations.)

       * ### Types of metadata in EcoPortal
         We represent the following types of metadata in EcoPortal:
           1. **Semantic resource metadata** (e.g., the ontology domain and coverage, provenance information, version information, additional references);
           2. **Semantic resource [metrics](https://github.com/lifewatch-eric/documentation/wiki/EcoTools#semantic-resource-metrics-in-ecoportal)** (mostly computable metrics such as the number of classes, etc.)
           3. **Mappings** between concepts in different Semantic resources;
           4. **Marginal notes** on concepts and mappings in the Semantic resources containing users’ comments, questions, and discussions;
           5. **Projects** that use Semantic resources in EcoPortal
           6. EcoPortal **Users**

       * ### Glossary
         - **Virtual semantic resources**: the list of semantic resources in the repository, with one entry per each “logical” semantic resource. Basically, the list that appears on the “**Browse**” page in EcoPortal.
         - **Core metadata properties**: metadata properties that appear on the "Semantic resources metadata” page. Not all properties associated with the semantic resource will generally appear there, as there are many minor ones that we don’t always want to display. 
         - **Summary metadata properties**: metadata properties that appear in the columns of the table on the “Browse” page and in the columns for versions and views on the metadata page for each semantic resources.

       * ### Functional Requirements
         Metadata drives much of the EcoPortal user interface, with the exception of the display of the semantic resources themselves. The list below is not exhaustive and we expect it to grow. However, it does cover major categories of requirements and some details on each. In the section on Implementation Details, we provide details on the implementation for all these calls.

         * **Browse semantic resources**
           - get all virtual semantic resources
           - for each virtual semantic resources, get the summary properties to fill in the rest of the table:
             - **name**
             - **version**
             - **author**
             - **uploaded on**
             - **url**

         * **Semantic resources metadata**
           - display property-value pairs for the core metadata properties
           - get a list of all views for the semantic resource
             - for each view, get the summary properties, such as description, version number, status, url
           - get a list of all versions for the semantic resource
             - for each version, get the summary properties, such as description, version number, status, url

         * **Submitting a new version of an semantic resources**
           - get a list of core properties and their ranges (the range determines the UI widget) in order
           - create a new metadata instance describing this semantic resource version and set property values

         * **Accessing the [metrics](https://github.com/lifewatch-eric/documentation/wiki/EcoTools#semantic-resource-metrics-in-ecoportal) of a semantic resources version**
           - get all available metrics for a specific semantic resource version
           - the metrics should be computed when the semantic resource is loaded into EcoPortal
           - Specific metrics are described on the [Semantic resource Metrics](https://github.com/lifewatch-eric/documentation/wiki/EcoTools#semantic-resource-metrics-in-ecoportal) section

         * **Search**
           Get a list of virtual semantic resources to provide filters for search

         * **Recent items**
           - provide the list of recent semantic resource uploads
           - provide the list of recent marginal notes, mappings, projects

         * **Notes**
           - for each concept, given its URL (real or virtual?), get all marginal notes associated with this concept:
             - marginal notes attached directly to the current version of this concept
             - marginal notes attached to earlier versions
           - the number of marginal notes for a semantic resource over a period of time?
           - the marginal notes created by a particular user
           - the marginal notes of a particular type (e.g., new term proposals)
           - any combination of the above (e.g., new term proposals from a user X)
           - Create a marginal note and associate it with a version of a concept

         * **Proposals**
           Proposals are a special kind of notes. Through proposals, the members of the community communicate with semantic resource developers, making suggestions for changes. The community here can be the ecological-semantic resource community at large, the users of the ontology, or a distributed community of semantic resource developers who use the notes capability to reach consensus.

           The main type of the proposal in the Ecoportal context is the proposal to add a new term. Annotators often need new terms and the notes can serve as an issue tracker, of sorts. The new term proposal is usually attached to the class in the hierarchy that would become its superclass (as in "Add a new term here". When creating a proposals users must be able to:

             - get an id for the new term right away so that they can use this id in their annotations.
             - specify some information for the new term, such as:
               - **preferred name**
               - **synonyms**
               - **definition**
               - **superclass** for the new term (by default, the class to which the proposal is attached)
               - **contact information** (for contact during the curation process)
               - **comment**

         * **All mappings**
           Each of the service should return both the full id and the short id of the mapped concepts and we should probably provide the lookup capability by both types of ids (but definitely by the full id):

             - for each virtual semantic resource, get the number of mappings to and from that semantic resource
             - for each semantic resource, get all the mappings (grouped by target semantic resource)
             - remove all mappings for a semantic resource (or all mappings between two semantic resources) -- to enable update of mappings when semantic resource evolves
               - optional parameter: restricted to mappings created by a specific user and/or algorithm
             - **process bulk mappings**:
               - Given a tab-delimited file with mappings (source semantic resource id, source concept id, target semantic resource id, target concept id, mapping type) + provenance data, create the mappings
             - **search mappings**:
               - find mappings by specific author and/or algorithm
               - grouped by semantic resource
               - essentially a query to restrict mappings by any piece of metadata about them
             - possibly additional aggregated data that is required to present the tag cloud on the semantic resource metadata page

         * **Mappings for a concept**
           - for each concept, given its URL (real or virtual?), get all mappings associated with this concept:
             - mappings attached directly to the current version of this concept
             - mappings attached to earlier versions
           - create a new mapping and attach it to the current version of the concept

         * **Views**
           - each view is itself an ontology and can have metadata, be explorable, etc.
           - a view is defined on a specific version of an ontology
           - there is a notion of a "virtual view" (cf. "virtual semantic resource"): for example, a view of Liver-related concepts in FMA created for a particular purpose
             - each virtual view will have at least one version but can have several
             - a virtual view has some metadata attached to it (name, contact, etc.)
             - each version of the view also has its own metadata (inherited from semantic resource metadata, but with additional fields)
           - we must be able to represent views on views
           - we must be able to represent views that include more than one semantic resource

         * **Projects**
           - get a list of projects
           - for each project, get the property-value pairs:
             - **name**
             - **description**
             - **people**
             - **institution**
             - **homepage**
           - project-specific page


    2. ### Architecture
       We describe the types of metadata that **EcoPortal** has and the representation of this metadata in the **BioPortal Metadata ontology**. This ontology contains classes corresponding to the description of ontology metadata, mappings, reviews, marginal notes, projects, and users. The classes define specific properties for each type of metadata and the links between them.

       The concrete metadata that users contribute to **EcoPortal** is represented in the **BioPortal Metadata Knowledge Base**. This knowledge base does not define any classes, it simply imports the **BioPortal Metadata Ontology**. The knowledge base contains instances of the classes defined in that ontology. When a service or another API call requests metadata information, the implementation queries the **BioPortal Metadata Knowledge Base** for the corresponding instance information.

       We process the **BioPortal Metadata ontology** in exactly the same way as we process all other ontologies in **EcoPortal**: it is represented in the EcoPortal index, users can comment on it and reference it. The **BioPortal Metadata Knowledge Base** is also an **OWL ontology**, but it has a special status and EcoPortal user interface does not directly display it in EcoPortal. Instead, it queries it whenever it needs to access any metadata

       The **[BioPortal Metadata Ontology](http://protege.stanford.edu/ontologies/metadata/BioPortalMetadata.owl)** imports three other OWL ontologies:

       1. The **Ontology Metadata Vocabulary (OMV)** describes most of the metadata for ontologies themselves (e.g., domain, author, version number, ontology language, etc.)
       2. The **[Protégé Changes ontology](http://protege.stanford.edu/ontologies/ChAO/changes.rdfs)** provides the definitions for generic annotations (the `Annotation class`) and ontology components that they annotate.
       3. The **[Mappings ontology](http://protege.stanford.edu/ontologies/mappings/mappings.rdfs)** provides vocabulary for describing one-to-one mappings between concepts and corresponding metadata

       The **BioPortal Metadata ontology**, by importing these three ontologies, can use all the classes and definitions from there and extend these definitions. The specific metadata is represented as instances of corresponding classes.

       * ### Classes and properties in the BioPortal Metadata ontology

         * **Representing ontology metadata and provenance information**  

           The metadata about ontologies themselves is represented mostly using the **OMV** vocabulary (namespace prefix “OMV”). OMV is the ontology developed jointly with the **NeON consortium** and accounts for much of the ontology metadata, including provenance information, static values (number of classes, etc.), licensing information, and so on.

           * **The class OMV:Ontology**  
             The main class in OMV is **OMV:Ontology**. It contains a set of metadata for a particular version of the ontology. Some properties of interest, among others, are:  
               - name
               - acronym
               - creationDate
               - description (range: String)
               - documentation (range: URL)
               - endorsedBy (range: OMV:Party)
               - one of the instances to fill in this value is OBOFoundry, an instance of OMV:Organisation
               - domain
               - ontologyLanguage
               - keyClasses
               - keywords
               - ...
             We also add some instances for ontology engineering tools and methodologies to account for **OBO ontologies** (OBO-Edit tool and the DAG ontology structure) and to include the OBO Foundry, caBIG, and others as endorsing organizations.

           * **Full list of properties for instances of OMV:Ontology**  
             Here is the full list of properties for instances of the class `OMV:Ontology`. It includes the properties that are added in the **BioPortal metadata ontology**, in addition to the ones that were inherited from OMV.

               - `designedForOntologyTask`: a textual description of the task for which the semantic resource was designed
               - `endorsedBy`: organizations that endorsed the semantic resource (e.g., caBIG, OBO Foundry, WHO, etc.)
               - `hasContributor`: names of contributors to the semantic resource
               - `hasCreator`: the creator of the semantic resource
               - `hasDomain`: a category that describes the semantic resource, from a pre-defined list of categories (e.g., Anatomy, names of specific organisms, Diseases, etc.)
               - `hasFormalityLevel`: is it a taxonomy, a formal ontology, etc.
               - `hasLicense`: license under which the semantic resource is distributed
               - `hasOntologyLanguage`: the language in which the semantic resource was developed
               - `usedOntologyEngineeringTool`: the tool that was used to develop the semantic resource
               - `currentVersion`: version number
               - `URI`: the URI of the semantic resource
               - `acronym`: the semantic resource acronym
               - `creationDate`, modificationDate
               - `description`: description of the semantic resource
               - `keyClasses`: the list of key classes in the semantic resource
               - `keywords`: the list of keywords describing the semantic resource
               - `name`: name of the semantic resource
               - `status`: alpha, pre-production. production, etc.
               - `hasContactEmail`, hasContactEmail: contact information for the semantic resource authors (can be a mailing list)
               - `urlPublications`: a link to the list of publications about the semantic resource
               - `urlHomepage`: the homepage for the semantic resource (different from URI; this is a page intended for humans_
               - `synonymProperty`: which property holds the synonyms for class names (default: [`skos:altLabel`](https://www.w3.org/2004/02/skos/core#altLabel))
               - `preferredNameProperty`: which property holds the preferred names for classes (default: [`rdfs:label`](https://www.w3.org/2000/01/rdf-schema#label))
               - `documentationProperty`: which property holds the class definitions (default: [`skos:definition`](https://www.w3.org/2004/02/skos/core#definition))
               - `authorProperty`: which property holds the author of a class (default: [`dc:creator`](http://purl.org/dc/elements/1.1/creator))

             Administration and maintenance in EcoPortal; database information for finding the semantic resource in EcoPortal. These properties are specific to the EcoPortal implementation:

               - `administeredBy`: the EcoPortal user who administers the semantic resource
               - `codingScheme`: used for UMLS terminologies
               - `fileNames`: the name of the file for downloading the semantic resource
               - `filePath`: the location of the file for downloading the semantic resource
               - `isFoundry`: is the semantic resource pulled from the OBO Foundry site?
               - `oboFoundryID`: the id of the semantic resource on the OBO Foundry site (used for OBO Pull)
               - `isManual`: is semantic resource uploaded directly to EcoPortal or pulled from a different repository (such as OBO Foundry)
               - `isRemote`: is the semantic resource uploaded to EcoPortal or did the authors provide only metadata, but not the semantic resource itself
               - `uploadDate`: the date when the semantic resource was uploaded to EcoPortal

             Properties for handling semantic resource versioning:  

               - `hasPriorVersion`: a pointer to the earlier version of the semantic resource
               - `isVersionOfVirtualOntology`: a pointer to the "virtual semantic resource" instance -- the container for all versions of the same semantic resource
               - `id`: EcoPortal internal version number

           * **The class VirtualOntology**  

             A class **VirtualOntology** collects the information about each virtual semantic resource in the repository, all its versions and views. There is one instance of the **VirtualOntology** class for each virtual semantic resource in EcoPortal. Each such instance has the following properties:

               - `currentVersion` (range: `OMV:Ontology`) is a pointer to the metadata describing the current version of the semantic resource;
               - `ontologyName` (range: `String`) provides a name for the semantic resource (e.g., “FISHTRAITS Thesaurus"); we don’t technically have to have it as we can get it from the current version, but it may be useful to have it here for convenience (but need to remember to update it)
               - `virtualURI` (range: `URI`) provide a virtual URI for this semantic resource; it could also be an semantic resource ID, as used in EcoPortal now
               - `hasView` (range `OMV:Ontology`) provides a collection of instances of the `OMV:Ontology` class corresponding to the views of this virtual ontology
               - `hasVersion` (range `OMV:Ontology`) provides a collection of instances of the `OMV:Ontology` class corresponding to the versions of this virtual semantic resource

           * **The class Project**  

             A class **Project** contains the information about each project. This information is represented as instances of the Project class. Each project has the following properties:

               - `projectName` (range: `String`)
               - `description` (range: `String`)
               - `institution` (range: `String`)
               - `homepage` (range: `URL`)
               - `administrator` (range: `User`)
               - `hasContactInformation` (range: `String`)
               - `usesOntologies` (range: `VirtualOntology`)

           * **The class BioPortalUser**  

             A class **BioPortalUser** extends the class `OMV:Person` and `foaf:Person`. In addition, each user has the following properties:

               - `userName` (range: `String`)
               - `createdReviews` (range: `Review`)
               - `createdMarginalNotes` (range: `changes:Annotation`)
               - `createdMappings` (range: `mappings:Mapping`)

         * **Representing marginal notes**  

           **Marginal notes and ontology reviews** instances contain the content of the notes and reviews, their types, and the provenance information for them. **The Protégé Changes ontology** provides several key classes for representing semantic resource components and annotations and we extend these classes with several classes and properties relevant to EcoPortal. The classes and properties below describe annotations:

           * **The class changes:AnnotatableThing**  
             The class `changes:AnnotatableThing` represents anything that can be annotated, including ontology components, ontologies themselves, mappings, other annotations, etc. This class has the following key property:

               - `changes:associatedAnnotations` (range: `changes:Annotation`) links to all annotations that are associates with this object

               The subclasses of changes:AnnotatableThing:

               - `changes:OntologyComponent` (represents classes and properties; we will use this class to encapsulate how we address individual classes and properties)
               - the class `Ontology` added in the **BioPortal Metadata ontology** to represent semantic resource as a whole as a target of a review
               - `changes:Annotation`, includes marginal notes and reviews.


           * **The class changes:Annotation**  
             Instances of the class `changes:Annotation` represent reviews and marginal notes, as well as notes on mappings and other reviews. For now, marginal notes will be direct instances of Annotation because we do not distinguish between different types of marginal notes, such as questions or proposals. This class has the following key properties:

               - `changes:annotates`, which is the inverse of the property `changes:associatedAnnotations`. This property has instances of `changes:AnnotatableThing` as its value. Thus, it refers to the exact version of a concept or a semantic resource for which annotation has been created.
               - `annotatesByVirtualID` contains the virtual id for the semantic resource or the concept that this annotation annotates. We need this property for efficient retrieval so that we can query by the id.

               We will use two subclasses of the class `Annotation`:

               - the class `Review` that represents the reviews of the semantic resources.
               - the class `Proposal` (and its subclasses) to represent structured proposals

           * **The class changes:Proposal**  

             Many of the structured notes in EcoPortal are proposals for semantic resource changes. We represent several types of change proposals:

               - New term proposal (class `changes:NewEntityProposal`): a structured proposal to create a new term in a semantic resource. It contains the following fields:
                 - Generated ID (property `changes:entityID`): an automatically generated id for the new term that the proposer can use while the semantic resource curators are adding the term to the semantic resource
                 - Preferred name (property `changes:preferredName`): preferred name (label) for the new term
                 - Synonyms (property `changes:synonyms`): synonyms for the new term
                 - Definition (property `changes:definition`): proposed definition for the new term
                 - Superclass (property `changes:parent`): proposed parents of the new term (the note is usually attached to the proposed parent; so, by default the value for `changes:parent` is the same as the value for `changes:annotates`)
                 - Comment (property `changes:reasonForChange`): a free-text comment explaining the reason for the proposed change
               - New hierarchical relationship proposal (class `changes:ChangeHierarchyProposal`): a proposal to change the location of the class in the hierarchy. It contains the following fields:
                 - Hierarchical relationship (property `changes:relationType`): The hierarchical relationship that needs to be changed (e.g., part-of or subclass-of)
                 - Old parent (property `changes:oldParents`): the old parent in the hierarchy (the proposal is usually attached to the old parent; so, by default the value for `changes:oldParents` is the same as the value for `changes:annotates`)
                 - New parent (property `changes:newParent`): where the class should be moved
                 - Keep the old parent? (property `changes:moveOrCopy`): should the proposed new parent be added to the list of parents (copy) or should the old parent be removed and the class should be moved to the new parent (move)?
               - Change property value proposal (class `changes:PropertyValueChangeProposal`): change a value for a property or create a new value. Contains the following fields:
                 - New value (property `changes:newValue`): the new/added value for the property
                 - Old value (property `changes:oldValue`): the property value the new value will be replacing (if any; if this property is false, then it is a proposal to add a new value, rather than replace an old one).
               - Retire a concept (class `changes:RetireProposal`): proposal to retire the concept to which it is attached
               - Split a concept into two concepts (class `changes:SplitProposal`): a proposal to split the concept to which this note is attached into two concepts. The fields are:
                 - Generated ID (property `changes:entityID`): an automatically generated id for the new term that the proposer can use while the semantic resource curators are adding the term to the semantic resource
                 - Preferred name (property changes:preferredName): preferred name (label) for the new term
                 - **Note**: `changes:SplitProposal` will probably be a subclass of `changes:NewEntityProposal`.

               - Merge this concept with another concept (class `changes:MergeProposal`): Merge the selected concept into another concept. The expected side-effect is that the current concept will be retired (Thus, `changes:MergeProposal` may need to be a subclass of `changes:RetireProposal`). The fields are:
                 - Merge with (property `changes:targetEntity`): what to merge the current entity with.



         * **Representing Mappings**  

           The **Mappings ontology** represents different types of mappings and the corresponding metadata. More details on the mapping metadata in a separate document. We define the mapping semantic resource for EcoPortal to represent one-to-one mappings. This ontology has the key classes described below. 

           * **The class mappings:One_to_one_mapping**  
             A class `mappings:One_to_one_mapping` represents a mapping between any two concepts (usually, from different semantic resources) It has the following properties (all in the `mappings` namespace:

               - `source` (range: `URL`)
               - `target` (range: `URL`)
               - `relation` (range: `URL`)
               - `mapping_metadata` (range: `Mapping_Metadata`)

               In practice, for each source and target, we will have a property for:

               - virtual ontology id
               - ontology version id
               - full concept id

               **Note:** Currently mappings are stored using the short id for the concept. We will need to replace the short ids with full ids when we store the mappings in the back end.

           * **The class mappings:Mapping_Metadata**  
             A class `mappings:Mapping_Metadata` represents the metadata about each mapping:

               - `applicationContext` (range: `String`)
               - `mappingSource` (range: `mappingSource`, a class with three subclasses algorithm, organization and application)
                 - `algorithm` name, url, algorithm
                 - `organization` name, url, contact info
                 - `application` name, url, contact info
               - `mappingType` (range: automatic or manual)
               - `comment` (range: `String`)
               - `date` (range: `date`)
               - `dependency` (range: `One_to_one_mapping`)
               - `externalReferences` (range: `String`)
               - `submittedBy` (range: undefined)
               - `verified` (range: undefined)  

               Note that we change the range for `mappings:source` and `mappings:target` to be `changes:Ontology_Component`. Thus, we will re-use whatever solution we choose to represent targets of annotations. Because one can also add comments to mappings, we add `changes:AnnotatableThing` as another superclass of the class `One_To_One_Mapping`. Thus, `One_To_One_Mapping` now has `changes:associatedAnnotations` as one of its properties.             

         * **Representing Metrics**  

           Please refer to the [Semantic resource Metrics](https://github.com/lifewatch-eric/documentation/wiki/EcoTools#semantic-resource-metrics-in-ecoportal) page for the details of metrics representation in EcoPortal. 

         * **Representing Views**  

           We treat a view as a semantic resource and therefore the representation of views parallels the representation of semantic resources themselves.  
           The representation described here is flexible enough to address all the requirements that we identified. While the representation is somewhat complex to allow the full flexibility (views on views, versions of views, etc.), the user interface will hide most of the complexity.  
           Just as we have a `VirtualOntology` class as a container for all versions of a particular semantic resource, we have a class **VirtualView** to represent a container of all versions of a particular view. The instance of the `VirtualView` will point to all specific versions of the view. These specific versions are instances of the class `OntologyView`, which is a subclass of the `OMV:Ontology` class. Each instance of `OntologyView` (i.e., a specific version of the view), points to the specific version of the "base" semantic resource that was used to create this view.  

           * **The class OntologyView**  

             The class `OntologyView` is the main class that represents the metadata about a specific version of the view. This class is a subclass of the class `OMV:Ontology`, which represents the metadata about a specific version of an semantic resource. Any specific version of a view is fundamentally just an semantic resource; thus it inherits all the metadata properties of the `OMV:Ontology` class (copied below for convenience):  

               - `name`
               - `acronym`
               - `creationDate`
               - `description` (range: `String`)
               - `documentation` (range: `URL`)
               - `endorsedBy` (range: `OMV:Party`)
                 - one of the instances to fill in this value is OBOFoundry, an instance of `OMV:Organisation`
               - `domain`
               - `ontologyLanguage`
               - `keyClasses`
               - `keywords`  

               In addition to inheriting all the metadata properties from that describe all EcoPortal semantic resources, we need to provide additional metadata for each version of a view:

               - `viewDefinition` (range `String`) has the textual representation of the view definition. This definition can be a query that was used to create the view, a set of traversal directive (as in Prompt), or any other way that specifies how the view was extracted. (Question: is the type `String` sufficient here or will we need something more structured?)
               - `viewDefinitionLanguage` (range: `ViewDefinitionLanguage`) defines the language that was used to define the view (e.g., the query language, such as `SPARQL`, for a view that was generated by a query). The instance of the class `ViewDefinitionLanguage` will have all the pertinent attribute of the language (name, creator, url) as well as the specific version that was used for the view.
               - `viewGenerationEngine` (range: `ViewGenerationEngine`) defines the engine that was used to compute the view. The instance of the class `ViewGenerationEngine` will have all the pertinent attribute of the engine (name, creator, url) as well as the specific version that was used to generate the view.

           * **The class VirtualView**

             The class `VirtualView` collects the information about all the versions of a particular view. This class is a subclass of the `VirtualOntology` class. Thus, it inherits all of its properties. However, we restrict the range of values for the properties `currentVersion`, `hasView` and `hasVersion` to instances of the `OntologyView` class. Here is the summary of the inherited properties for the class `VirtualView`, with the corresponding restrictions:

               - `currentVersion` (range: `OntologyView`) is a pointer to the metadata describing the current version of the view;
               - `ontologyName` (range: `String`) provides a name for the view 
               - `virtualURI` (range: `URI`) provide a virtual URI for this view; it could also be a semantic resource ID, as used in EcoPortal now
               - `hasView` (range `OntologyView`) provides a collection of instances of the `OntologyView` class corresponding to the views of this view (i.e., views on views)
               - `hasVersion` (range `OntologyView`) provides a collection of instances of the `OntologyView` class corresponding to the versions of this virtual view
               There is also one additional property defined for the class `VirtualView`:

               - `isVirtualViewOf` (range: `VirtualOntology`) is a pointer to the "base" semantic resource or semantic resources from which the view is created. Note that we may later decide not to use this property as there may be a situation as the set of "base" semantic resources is different for different versions of the view. If we want to allow for such evolution, then we don't want to store the "base" semantic resource (or semantic resources) at the level of the `VirtualView`. We can always infer this information from the specific versions that we access through the property `hasVersion`.  

  <a name="ecoportalmetadata"/>

  * ## EcoPortal Metadata
    TODO

<a name="updateresource"/>

* ## Updating an existing Semantic Resource submission

   If your semantic resource already is in EcoPortal and you have a new version, it can be updated in one of two ways if you are logged in as a manager of the semantic resource.

   If the original submission was set to automatically update from a source URL, you can learn the source URL using the Submissions edit icon (pencil icon to the right of the Submissions header on the Summary page). EcoPortal examines the content at this URL nightly, and re-submits the content if it has changed in any way (determined by the checksum). If the updated submission does not parse, the semantic resource manager(s) should be notified via email.

   If the original submission was not set to automatically update, or if you want to update the semantic resource immediately, you can upload the semantic resource directly from your computer. This will begin the upload process immediately, and schedule the semantic resource to be parsed shortly thereafter. (After the successful submission, don't forget to re-enter the URL and setting for the automatic update process, if you want that to be enabled.) Usually semantic resource parsing is complete within a few minutes to an hour, except for large semantic resources; semantic resource indexing and automatic mappings occur overnight (Pacific Time).

   To begin this process, click on the plus sign to the right of the Submissions header on the Summary page. This gives you a chance to update the metadata for the submission, and change the way it is uploaded to EcoPortal (manually from a local file, or automatically from a URL).

<a name="updatemetadata"/>

* ## Updating metadata for your submission

   If you just want to change the metadata for your semantic resource's latest submission, use the Submissions edit (pencil) icon to the right of the Submissions header on the Summary page. Although the UI implies the new semantic resource will be downloaded, this should not occur if you do not change the download settings; only your metadata changes will be saved.

<a name="updatesettings"/>

* ## Updating Semantic Resource settings

   To change the settings for the semantic resource—this includes things like name, administrators, viewing restrictions, categories, and whether the semantic resource is a View of another semantic resource—click on the edit (pencil) icon to the far right of the semantic resource name (at the top of the page).
Note that you can not change the semantic resource acronym, because EcoPortal uses this as a primary key and identifier for the semantic resource. If you want your semantic resource to have another acronym, you would need to resubmit it as a new semantic resource, using the new acronym, and then ask us to delete or deprecate the previous semantic resource.



