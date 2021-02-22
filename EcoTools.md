***

> - [Home Page](#homepage)  
>   * [Login EcoPortal](#loginecoportal)
>   * [Registration EcoPortal](#registrationecoportal)
> - [Tools](#tools)
>   * [Browse](#browse) 
>     * [Menu Area](#menuarea)  
>       * [Classes](#classestab)
>       * [Properties](#propertiestab)
>       * [Notes](#notestab)
>       * [Mappings](#mappingstab)
>       * [Widget](#widgettab)
>     * [Details Area](#detailsarea)  
>     * [Download Area](#downloadarea) 
>     * [Metrics Area](#metricarea)
>     * [Submission Area](#submissionarea)
>     * [View Area](#viewarea)  
>     * [Project Area](#projectarea)
>   * [Search](#search) 
>   * [Mappings](#mappings) 
>     * [Mapping Sources](#mappingsources)  
>     * [Mapping Relationship](#mappingrelationships)  
>   * [Recommender](#recommender) 
>   * [Annotator](#annotator) 
>   * [Projects](#projects) 
>   * [Vocbench](#vocbench)
>     * [Login VocBench EcoPortal](#loginvb)
>     * [Registration VocBench EcoPortal](#registrationvb)

***

<a name="homepage"/>

## Home Page
The EcoPortal Home Page is constituted by:
  - a header that includes the logo on the left and the navigation bar to the right;
  - two calls to actions and some statistical information as plain content;
  - a footer that includes all the support information.  

![EcoPortal](https://github.com/lifewatch-eric/documentation/blob/main/assets/img/EcoPortal.png)

  - **NavBar Ecoportal**  
    The navigation bar on the upper right side of the web page includes 4 menu items to navigate within EcoPortal:
      1. **Login** - to access the login/registration form.
         If you are already logged in, your username will be displayed here. 
      2. **Tools** - to access the list of tools provided by EcoPortal, that are:
         - Browse(link)
         - Search
         - Publish
         - Annotator
         - Mappings
         - Recommender
         - VocBench
      3. **Support** - to ask for support in relation to questions, error reports, feedback, etc. by means of a user-friendly contact form.
      4. **About Us** - information in relation to who we are, what **LifeWatch ERIC** is and what **EcoPortal** is.  

The Home Page contains two sections where you can quickly view or query the available resources. In particular:  
  - you can quickly search for terms by entering a class name into the "Search for a class" field in the form to be redirected to the page showing the results;
  - you can start entering free text in the "Find a semantic resource" field in order to quickly find the resource you are interested in by using the autocompletion functionality and then selecting the summary page;   

Moreover, you can also see the EcoPortal statistics such as number of published resources, number of classes, etc.

  - **Footer**  
    The footer includes all EcoPortal support links, divided into 4 sections:  
      1. **Products**:
         -  EcoPortal REST API(link): to access the API Documentation of EcoPortal.
      2. **Support**:
         -  Contact Us: to ask for support in relation to questions, error reports, feedback, etc. by means of a user-friendly contact form
         -  Help: to access information on how to get started and how to find documentation
         -  EcoPortal Wiki Documentation: to access this online documentation.
      3. **About**:
         -  About us: to read information in relation to who we are, what LifeWatch ERIC is and what EcoPortal is.
         -  Team: to see the EcoPortal team members
         -  Project: to view selected projects which make use of EcoPortal resources. To add your project to this list, click the "Create New Project" button. You must be logged into EcoPortal to create a new project. 
      4. **About - shortcuts** to access our social media channels.

**EcoPortal** provides access to ecological semantic resources and tools for working with them. EcoPortal allows you to:
 * [browse](#browse) the semantic resources;
 * [search](#search) for a term across multiple semantic resources;
 * [publish](#publish) a semantic resource;
 * [browse mappings](#mappings) among terms in different semantic resources;
 * [receive recommendations](#recommender) on which semantic resources are most relevant for a given corpus;
 * [annotate text](#annotator) with terms from semantic resources;
 * [search ecological resources](#resourceindex) for a given term;
 * [browse a selection of projects](#projects) that use EcoPortal resources;
 * [create and edit semantic resources](#vocbench) with Vocbench Editor.

<p align="justify">
All information available through the EcoPortal website is also available through the <a href="http://ecoportal.lifewatch.eu:8080/documentation" target="_blank">EcoPortal Web service REST API</a>. Please see <a href="./../Developer" target="_blank">REST API documentation</a> for more information.
</p>


<a name="loginecoportal"/>

* ## Login EcoPortal

  Login EcoPortal: [link](http://ecoportal.lifewatchitaly.eu/login?redirect=http%3A%2F%2Fecoportal.lifewatchitaly.eu%2F)

<a name="registrationecoportal"/>

* ## Registration EcoPortal

   Registration EcoPortal: [link](http://ecoportal.lifewatchitaly.eu/accounts/new)

<a name="tools"/>


***

# Tools

<a name="browse"/>

* ## Browse 
  The Browser tool allows you to search semantic resources. When you open the browser page, to find a semantic resource you have two options:
    1. you can go through the list and select the semantic resource to see more detailed information;
    2. you can start typing the semantic resource name or abbreviation in the “Search…” field.  
   
   ![Browse page screen](TODO)  

   In both cases, you can further refine your search by using the filters provided on the left-hand side of the page. To add a filter to your search, click the checkbox or filter label. Upon selecting the filter, the search will be updated to show results which contain the selected filter. Repeat the process to add additional filters.
   Moreover, you can sort the list by choosing the desired criteria (upper right side of the list of resource):
     - Popular: number of visits to the semantic resource
     - Size: by the number of classes or concepts
     - Projects: the number of projects where the semantic resource is used
     - Notes: the number of notes issued for that semantic resource
     - Upload Date: date of last submission  
   Furthermore, once logged into EcoPortal, in the "Account Settings" section, you can select only the semantic resources that you need to see without viewing others. 
   
   ![Custom semantic resource set: in Settings Page Account](TODO)  

   To access semantic resources programmatically, see our [Resources REST API documentation](http://ecoportal.lifewatch.eu:8080/documentation#nav_resource_endpoints) (then take a look under Media Types). You will be able to see semantic resources that are marked “Public” because submitters have the facility to control who can browse the terms in their semantic resources by marking them with “Public” or “Private” visibility. In order to browse the terms in these private resources you have to be [logged](#loginecoportal) into EcoPortal and have access to the semantic resource. In particular:
     - for **private semantic resources**, the submitter directly controls the access. In order to gain access to a specific private semantic resource you have to contact the submitter and you must be registered in EcoPortal. Private semantic resources will not be indexed in the search.
     - for **public semantic resource**: the resources are accessible and can be viewed by all users even if they are not logged in.  
   
   In the same browser page, you will find the “Publish New Semantic Resource” button on the upper-left part of the page, but you need to be logged in to EcoPortal to perform this operation. Once you click the button, you have to select the required fields (marked with a red *) as described in [”How to publish a semantic resource”](https://github.com/lifewatch-eric/documentation/wiki/Publishing-Semantic-Resources#howtopublish).  

   Once opened the selected semantic resource, the summary page will show the different areas:  
     1. [menu area](#menuarea)
     2. [details area](#detailsarea)
     3. [download area](#downloadarea)
     4. [metrics area](#metricsarea)
     5. [submission area](#submissionarea)
     6. [views area](#viewsarea)
     7. [project area](#projectarea)
   
   ![Summary page semantic resource](TODO)  


   <a name="menuarea"/>

  * ### Menu Area 
    The menu area allows you to: 
      - View classes
      - View properties
      - View and edit notes
      - View and edit mappings
      - Select a widget  
     
     <a name="classestab"/>

     **Classes**

     ![Classes Page](TODO)  
     
     In the summary page of the semantic resource, when clicking on Tab **Classes**, you will see:
       - on the top of the left column a search field for classes and concepts discovery; below  the navigation tree of the concepts or interactive classes, whether it is ontology or controlled vocabulary;
       - on the right column an area with Details, Visualization, Notes and Mappings related to the selected class/concept:  
         - **Details**: tab showing properties and relationships associated with the selected class/concept. The properties shown will differ according to the representation model of the resource (SKOS; OWL, UMLS; OBO). The custom properties are also displayed, for example: ID, created, definition, etc.
         - **Visualization**: EcoPortal displays semantic resources as a graph in which the resource concepts are represented by nodes and the relationships among concepts are displayed as edges among the nodes. By default, the most basic directional relationships (parent/child relationships) are identified by a solid navy-blue line with an arrow pointing to the child concept. Mappings are identified by a solid light-grey line. However, depending on the construction of your semantic resource, EcoPortal can display other types of relationships.  

           ![Visualization Page](https://github.com/lifewatch-eric/documentation/blob/main/assets/img/UISemanticResources/displaysconceptsmappings.png)  

         - **Notes**: tab showing all the notes issued by EcoPortal users in relation to the selected class/concept. You must be logged in to be able to issue generic comments or proposals regarding new classes, new relationships or to change properties.
         - **Class Mappings**:tab showing all the mappings associated with the selected class/concept. For each mapping you can see:
             - mapping to: the name of the selected class/concept mapped to the class/concept of another resource;
             - semantic resource: the semantic resource of the mapped class/concept;
             - source: the mapping algorithm.  
            Mappings with source equal to [LOOM](TODO) are automatically identified by EcoPortal. 
            Furthermore, you can click on the "Create new Mapping" button to manually insert mappings by filling in the following fields: target semantic resource or view; target class; details; comment; mapping relation type.

           ![Class Mappings Page](TODO)  

     <a name="propertiestab"/>

     **Properties**  
     In the summary page of the selected semantic resource, when clicking on **Tab Properties**, you can see all the properties used within the selected semantic resource. The same as for the Classes tab, the interactive property tree is shown on the left, while the property details are shown on the right.
     
     ![Property details Page](TODO)  

     <a name="notestab"/>

     **Notes**  
     In the Notes tab you can see all the comments or proposals issued by registered EcoPortal users. You can add comments or proposals only if you are registered and logged in by clicking on the "Add Comment" and "Add Proposal" buttons.  

     ![Notes section details Page](TODO)  

       - **Add a new comment:** you can send a comment to the owner of the resource by specifying the subject and writing a free text comment.  
         ![Add new comment form](TODO)  
       - **Add a new proposal:** you can send a proposal to the owner of the resource to modify or create new relationships or classes/concepts.  
         ![Add new proposal form](TODO)  
       - **Subscribe/Unsubscribe to notes emails:** you can subscribe to receive emails whenever comments or proposals from other users are provided by clicking on the "Subscribe to notes emails" link. You can manage your subscriptions on the “Account Settings” page and click on “Unsubscribe” link to stop receiving emails.	

     <a name="mappingstab"/>

     **Mappings**  
     In the **Mappings tab** you can see all mappings of the selected semantic resource. The table includes two columns: Semantic Resource and Mappings. The first identifies the semantic resource where mappings were found, and the second shows the number of mappings. You can click on a semantic resource to see all the mappings found.

     ![Mappings Page Resource](TODO)  

     <a name="widgetstab"/>

     **Widgets**   
     In the **Widgets tab** you can see different types of widgets that you can use within a web page.
The types of widgets available within EcoPortal are:
       - **Jump To**: type a class in the selected semantic resource and jump to it in EcoPortal;
       - **Form Autocomplete**: fill in a field in your form with a class from the selected semantic resource; 
       - **Visualization**: display a visualization for a given class/concept in the selected semantic resource;
       - **Tree Widget**: display a tree for classes in the selected semantic resource with a search field.
     You can use the widgets only if you are registered in EcoPortal with an associated [API-KEY](TODO).  

     ![Widgets page](TODO) 


   <a name="detailsarea"/>

  * ### Details Area 
    In the detail area you can view the EcoPortal metadata schema present for the selected semantic resource. The metadata reported under the Details heading are taken from [metadata schema provided by BioPortal](https://www.bioontology.org/wiki/BioPortal_Metadata):

    <table>
      <tr>
        <td>
           ACRONYM  
        </td>
        <td>
           The semantic resource acronym
        </td>
      </tr>
      <tr>
        <td>
           VISIBILITY  
        </td>
        <td>
           Resource visibility: Private or Public. You will only read Private if you have access to that resource.
        </td>
      </tr>
      <tr>
        <td>
           DESCRIPTION  
        </td>
        <td>
           Description of the resource
        </td>
      </tr>
      <tr>
        <td>
           STATUS  
        </td>
        <td>
           Resource release status: alpha, pre-production. production, etc.
        </td>
      </tr>
      <tr>
        <td>
           FORMAT  
        </td>
        <td>
           Resource format: SKOS,OWL,UMLS,OBO
        </td>
      </tr>
      <tr>
        <td>
           CONTACT  
        </td>
        <td>
           Contact information for the resource authors
        </td>
      </tr>
      <tr>
        <td>
           HOME PAGE  
        </td>
        <td>
           The homepage for the resource:URL
        </td>
      </tr>
      <tr>
        <td>
           PUBLICATIONS PAGE  
        </td>
        <td>
           Resource publication page:URL
        </td>
      </tr>
      <tr>
        <td>
           DOCUMENTATION PAGE  
        </td>
        <td>
           Resource documentation page:URL
        </td>
      </tr>
      <tr>
        <td>
           CATEGORIES  
        </td>
        <td>
           Categories to which the resource belongs
        </td>
      </tr>
      <tr>
        <td>
           GROUPS  
        </td>
        <td>
           Groups to which the resource belongs
        </td>
      </tr>
    </table>

    In the **Additional Metadata** section, instead, you will find the [DataCite Metadata Schema v4.3](https://schema.datacite.org/) needed to obtain the [DOI (Digital Object Identifier)](https://www.doi.org/):

    <table>
      <tr>
        <td>
           IDENTIFIER  
        </td>
        <td>
           The DOI (Digital Object Identifier) or other identifier (e.g., PID) of the resource if it exists with the  format “10.1234/foo”.
        </td>
      </tr>
      <tr>
        <td>
           IDENTIFIER TYPE  
        </td>
        <td>
           Controlled List Value: DOI, Other
        </td>
      </tr>
      <tr>
        <td>
           RELEASE DATE  
        </td>
        <td>
           Date on which the resource is published / released on EcoPortal
        </td>
      </tr>
      <tr>
        <td>
           CREATORS  
        </td>
        <td>
          The main researchers/institution/organization involved in producing the resource, in priority order. May be a corporate/institutional or personal name.
        </td>
      </tr>
      <tr>
        <td>
           TITLES  
        </td>
        <td>
           A name or title by which a resource is known. The title is a controlled list of values: AlternativeTitle, Subtitle, TranslatedTitle, Other.
        </td>
      </tr>
      <tr>
        <td>
           PUBLISHER  
        </td>
        <td>
           The name of the entity that holds, archives, publishes prints, distributes, releases, issues, or produces the resource. This property will be used to formulate the citation, so consider the prominence of the role. In EcoPortal, if a DOI is requested, the publisher will always be: LifeWatch ERIC.
        </td>
      </tr>
      <tr>
        <td>
          PUBLICATION YEAR 
        </td>
        <td>
          The year when the data was or will be made publicly available.
        </td>
      </tr>
      <tr>
        <td>
           RESOURCE TYPE
        </td>
        <td>
           A description of the resource. E.g.: Controlled Vocabulary, Ontology.
        </td>
      </tr>
      <tr>
        <td>
           RESOURCE TYPE GENERAL
        </td>
        <td>
           The general type of a resource.
        </td>
      </tr>
    </table>

   <a name="downloadarea"/>

  * ### Download Area 
    On the right side of the summary page and above the metrics area there are two buttons for downloading metadata:
      - Json (DATACITE) button provides the DataCite metadata;
      - Json (ECOPORTAL) button provides all EcoPortal metadata.

      ![DownloadArea](TODO)

   <a name="metricsarea"/>

  * ### Metrics Area 
    This section describes the metrics that **EcoPortal** calculates for the semantic resources in its repository. EcoPortal calculates metrics when the semantic resource is uploaded and will store them as part of the [BioPortal Ontology Metadata](https://github.com/lifewatch-eric/documentation/wiki/Publishing-Semantic-Resources#bioportal-metadata). There are two groups of metrics:  
      - statistical metrics;
      - quality-control and quality-assurance metrics.
     Some metrics are meaningful only for semantic resources in a specific representation language (e.g., there are no individuals to count in the ontologies in OBO format).  

     ![Metrics Table](https://github.com/lifewatch-eric/documentation/blob/main/assets/img/UISemanticResources/metrics_Fish_Traits_thesaurus.png)

     **Statistical Metrics** are calculated on each semantic resource:  

       - **number of classes**: the number of named (not anonymous) classes in the semantic resource;
       - **number of individuals**: the number of individuals in the semantic resource;
       - **number of properties**: the number of properties or slots in the semantic resource;
       - **maximum depth**: the maximum depth of the hierarchy tree: 
         - for OWL, RDFS, Protege, and RRF ontologies, we consider only the "is-a" relationship as a hierarchical relationship;
         - for OBO format ontologies, we consider the following relationships as hierarchical relationships: "is-a", "has-part", "inverse" and "develops-from";
       - **maximum number of children**: the maximum number of children in the semantic resource;
       - **average number of children**: the average number of children at one level in the tree.

     **Quality-Control and Quality-Assurance Metrics** provide some indication of the quality of the semantic resource and help semantic resource authors to improve their quality. To improve their usefulness, we limit the size of lists for any one of these metrics to 200. Semantic resources with more than 200 classes in a category will still have the total number of classes in that category counted, but no list will be available. 

       - **classes with a single child**: a list of classes that have only one subclass in the is-a hierarchy. While technically there is no problem in having only one subclass, this situation often indicates that either the hierarchy is under-specified, or the distinction between the class and the subclass is not appropriate;
       - **classes with more than 25 children**: a list of classes that have more than direct subclasses. A class that has more than 25 subclasses is a candidate for which additional distinctions and categorization are needed;
       - **classes with no definition**: a list of classes that have no value for the definition property. For ontologies in OBO and RRF formats, the property for definition is part of the language. For OWL ontologies, the authors specify this property as part of the ontology metadata (the default is "skos:definition").

     For more details about the metrics generation, please visit [https://www.bioontology.org/wiki/Ontology_Metrics](https://www.bioontology.org/wiki/Ontology_Metrics).
     EcoPortal users will be able to access semantic resource metrics in two ways:
       - through the EcoPortal user interface, in the metrics area of the summary page (see example [here](http://ecoportal.lifewatchitaly.eu/ontologies/FISHTRAITS))
       - through a dedicated REST service that returns a JSON 

     In relation to the **REST** access, for example, the following **REST service** can be used:   

     http://ecoportal.lifewatch.eu:8080/ontologies/FISHTRAITS/metrics?apikey=YourAPIKey  

     The service returns a **JSON** that contains the version id for the semantic resource and the values for the metrics: 

     ```json 
     {
     "id": "http://193.204.79.110:8080/ontologies/FISHTRAITS/submissions/1/metrics",
     "classes": 2,
     "individuals": 220,
     "created": "2019-05-27T07:00:40-07:00",
     "properties": 0,
     "maxDepth": 0,
     "maxChildCount": 2,
     "averageChildCount": 2,
     "classesWithOneChild": 0,
     "classesWithMoreThan25Children": 0,
     "classesWithNoDefinition": 2,
     "submission": [
            "http://193.204.79.110:8080/ontologies/FISHTRAITS/submissions/1"
     ],
    "@id": "http://193.204.79.110:8080/ontologies/FISHTRAITS/submissions/1/metrics",
    "@type": "http://data.bioontology.org/metadata/Metrics",
    "links": {
            "ontology": "http://193.204.79.110:8080/ontologies/FISHTRAITS",
            "submission": "http://193.204.79.110:8080/ontologies/FISHTRAITS/submissions/1",
    "@context": {
            "ontology": "http://data.bioontology.org/metadata/Ontology",
            "submission": "http://data.bioontology.org/metadata/OntologySubmission"
      }
    },
    "@context": {
            "@vocab": "http://data.bioontology.org/metadata/"
     }
    }
     ```  

     If a given semantic resource has more than 200 classes identified for any single metric, then that metric will provide an error message in place of the class list. Two states are available:
       - **limitpassed**: it means that the 200-class limit was reached and passed. When this error  presents, it is followed by the total number of classes in the semantic resource that matches this metric;
       - **alltriggered**: it means that every class in the semantic resource matched this metric. 


   <a name="submissionarea"/>

  * ### Submission Area 
      
    ![SubmissionArea](TODO)

     In the submission area all submissions made for that resource are available. The table includes four columns:

       - **Submission**: shows the version loaded in EcoPortal with the labels next to it. The labels assigned automatically by the portal are parsed (the resource has been parsed), indexed (the resource has been indexed), metrics (the metrics for that resource have been calculated) and annotator (the resource is ready to annotate some text via [API](http://ecoportal.lifewatchitaly.eu:8080/documentation#nav_annotator) or the [Annotator tools](http://ecoportal.lifewatchitaly.eu/annotator)). **EcoPortal** indexes the latest submission. The previous submissions will show the "Archived" label, which means that submission will no longer be published;
       - **Release date**: shows the date (`mm/dd/yy`) when the new resource was released (manually set by the user);
       - **Upload date**: shows the date (`mm/dd/yy`) when the resource was published on EcoPortal for the first time (automatically set by the system);
       - **Downloads**: permits download of the resource in different formats SKOS, OBO, UMLS, OWL, CSV, RDF/XML, depending on the format of the resource. Furthermore, when more submissions are made for a resource, the system allows an automatic download report (Diff) of the differences between the submitted versions.

   <a name="viewsarea"/>

  * ### Views Area 
    In this area you can see the views for the selected semantic resource or create a new view. A view provides a manageable portion of a larger semantic resource for localized applications and users, if you are creating a resource as a view it means that:
      - it allows the precise extraction of sub-resources of a larger resource,
      - it allows for localized personalization and use of the larger portion of a resource,
      - it enables the interoperability between large semantic resources and applications.
     Each displayed view is linked for an easy consultation.

   <a name="projectarea"/>

  * ### Project Area 
    In this area you can see the projects using the selected semantic resource or create a new project. Each project displayed is linked for easy consultation.




   <a name="vieweditmappings"/>

   * ## Viewing and editing mappings

<p align="justify">To view all mappings for a semantic resource, choose the semantic resource from the "Browse" page and then select "Mappings" from the dropdown list.
To view the notes for a particular term, navigate to the semantic resource and term (using the "Browse" tab and select the terms item from the dropdown) and then select the "Mappings" tab in the right-hand panel.
</p>

   <a name="vieweditnotes"/>

   * ## Viewing and editing notes

<p align="justify">To view all notes for a semantic resource, choose the semantic resource from the "Browse" page and then select "Notes" from the dropdown list.
To view the notes for a particular term, navigate to the semantic resource and term (using the "Browse" tab and select the terms item from the dropdown) and then select the "Notes" tab in the right-hand panel.
</p>
<p align="justify"><b>Note</b>: This section contains information on all the functions concerning visualization (Classes> Visualization). It must be updated in the hypothesis that the migration to OntoPortal 3.0 is carried out. 
</p>
   <a name="displayconceptsmappings"/>

   * ## How EcoPortal displays concepts and mappings

<p align="justify">EcoPortal displays semantic resources as a graph in which the resource concepts are represented by nodes and the relationships among concepts are displayed as edges among the nodes. By default, the most basic directional relationships (parent/child relationships) are identified by a solid navy-blue line with an arrow pointing to the child concept. Mappings are identified by a solid light-grey line. However, depending on the construction of your semantic resource, EcoPortal can <a href="#adjustdisplayedge">display other types of relationships</a>. The concept that you use to start a visualization is highlighted with a black border.
</p>
<img align="center" src="https://github.com/lifewatch-eric/documentation/blob/main/assets/img/UISemanticResources/displaysconceptsmappings.png"/>
<br/><br/>
<p align="justify">You can visualize any semantic resource by opening the summary page of the semantic resource and clicking <b>Classes</b>. This displays details about the top-level concept in the semantic resource. From here, you can <a href="#viewconceptsmappings">view concepts and mappings</a>.
</p>
<p align="justify">You can also <a href="#viewconceptsmappings">visualize a summary of semantic resources mapped to a specified semantic resource</a> by clicking the <b>Mappings</b> tab from the EcoPortal home page.
</p>
   <a name="viewconceptsmappings"/>

   * ## Viewing concepts and Mappings
     
<p align="justify">To get started, open the <b>Details</b> page for a concept, and click the <b>Visualization</b> tab. This will open the Visualization panel and display the <a href="#display">Path to Root</a>, which contains the concept and all the parent concepts, including the root concept.<br/>
You can also display the "Term Neighbourhood", which contains the immediate parent and children of the current concept, or the "Mappings Neighbourhood", which contains the mappings for the current concept. To do this, click the dropdown arrow in the top-left portion of the Visualization panel, and select "Term Neighbourhood" or "Mappings Neighbourhood". From here, you can drag concepts around the screen to optimize viewing. You can also display mappings, other concepts, and adjust the style of the used visualization.
</p>
<div align="center">
<img src="https://github.com/lifewatch-eric/documentation/blob/main/assets/img/UISemanticResources/viewconceptmapping.png" alt="viewconceptmapping"/>
</div>
<br/><br/>

<p align="justify">When visualizing a semantic resource, you can display a menu of tools that allows you to work with and customize your visualization. To open the tools menu, click "Menu" in the upper-right corner of your visualization.
</p>
<div align="justify">
<ol>
  <li><b>Layout</b>: this tool allows you to control the <a href="#layouts">layout of the visualization</a>.</li>
  <li><b>Node Utilities</b>: this tool allows you to <a href="#searchconcepts">search for a concept</a> in your visualization or to <a href="#addconceptvisualization">add a concept by using its EcoPortal identifier</a>.</li>
  <li><b>Sharing</b>: this tool allows you to export a visualization for <a href="#sharesave">sharing with others</a>, or import a visualization that someone sent you.</li>
<li><b>Edge Types Displayed</b>: this option displays a list of all the <a href="#adjustdisplayedge">different concept relationships in your visualization</a>. It also allows you to change the colors of the lines used for each relationship, and dim (grey out) or remove the concepts associated with certain types of relationships.</li>
<li><b>Semantic resources and Concepts Displayed</b>: this option displays a <a href="#adjustdisplayedge">list of all the the concepts and semantics resources</a> displayed in your visualization. It also allows you to dim (grey out) or remove the concepts or semantic resources displayed.</li>
<li><b>Node Expansions Displayed</b>: this option displays a <a href="#worknodeexpansions">list of Expansion Sets</a> —groupings of concepts that you added to the visualization at a specific moment in time. It allows you to dim (grey out) or remove the concepts or semantic resources displayed without having to select one concept at a time.</li>
<li><b>Minimap</b>: this option displays a small overview of your visualization and is handy when you are working with many concepts, especially if they scroll off the screen. You can drag the grey box to focus your visualization on a particular area of interest.</li>
</ol>
</div>

<ul><li><h2>
<a id="undoingredoingactions" name="undoingredoingactions" class="anchor" href="#undoingredoingactions" aria-hidden="true"></a>Undoing and redoing actions</h2></li></ul>
<p align="justify">EcoPortal provides a few options for backing out of or reapplying a change to a visualization. To move back or forward one step, click the large back or forward arrow in the top-left portion of the Visualization panel. To go back or forward several steps, click the small arrow to display a dropdown list of previously performed or previously undone actions.<br/>
Please note that the undo and redo tools do not work with the check box-style filters in the tools menu. However, undo/redo will work if you have removed a concept, semantic resource, or node expansion from the tools menu. Moreover, the tools do not work with color changes, nor with layout changes that are not followed by the addition or removal of a node. In this way, moving a single node repeatedly will not make a long and useless undo list.
</p>

<ul><li><h2>
<a id="viewinformationconcept" name="viewinformationconcept" class="anchor" href="#viewinformationconcept" aria-hidden="true"></a>Viewing information about a concept or relationship</h2></li></ul>
<p align="justify">You can click a concept to display detailed information about it and the semantic resource that resides in. You can also hover on a line to <a href="#adjustdisplayedge">determine the type of relationship</a> between two concepts.
</p>
<ul><li><h2>
<a id="searchconcepts" name="searchconcepts" class="anchor" href="#searchconcepts" aria-hidden="true"></a>Searching for concepts</h2></li></ul>
<p align="justify">When working with visualization, you can search for a concept that is displayed in the graph. To do this, open the <b>Node Utilities</b> section of the tools menu and paste or type the characters or full name you would like to locate in the visualization. Click the <b>Locate Node</b> button. EcoPortal briefly highlights the matching concepts using an animated blue circle.
</p>
<ul><li><h2>
<a id="displayconcepts" name="displayconcepts" class="anchor" href="#displayconcepts" aria-hidden="true"></a>Displaying other concepts</h2></li></ul>
<p align="justify">Once you have visualized a concept, you can expand the visualization to include the child or mapped concepts from any item. To do this, click the light-blue arrow beneath the desired concept and then select:
</p>
<div align="justify">
<ol>
<li><b>Expand Concepts</b>: this option displays the children of the concept, if applicable.</li>
<li><b>Expand Mappings</b>: this option displays any mappings related to the concept, if applicable.</li>
<li><b>Refocus Node</b>: this will regenerate the visualization using the selected concept as the focus. All other nodes will be removed.
<li><b>Dim Node</b>: this option greys out the concept. For more information, see <a href="#removeconceptvisualization">Removing a mapping or concept from a visualization</a>.</li>
</ol>
</div>
<p align="justify">This makes it possible to visualize multiple semantic resources at once and see the relationships among them. To make it easier to see relationships, EcoPortal uses <a href="#controldisplayconcepts">colors to identify semantic resources</a>. However, depending on how many semantic resources you are working with, some colors may be duplicated. Every time you expand a concept or display mappings, EcoPortal treats this as an Expansion Set. The tools menu contains options for <a href="#worknodeexpansion">working with Expansion Sets</a> so that you can easily reduce or increase the complexity of visualization without having to manually adjust the display of multiple nodes.
</p>
<ul><li><h2>
<a id="addconceptvisualization" name="addconceptvisualization" class="anchor" href="#addconceptvisualization" aria-hidden="true"></a>Adding a concept to a visualization using its unique ID</h2></li></ul>
<p align="justify">Every concept stored in the system has a unique ID associated with it. This ID is a uniform resource identifier (URI) that looks like a Website address. You can find this ID by viewing the details associated with any concept.
</p>
<ul><li><h2>
<a id="removeconceptvisualization" name="removeconceptvisualization" class="anchor" href="#removeconceptvisualization" aria-hidden="true"></a>Removing a concept from a visualization</h2></li></ul>
<p align="justify">If a concept is no longer of interest to you, you can grey out the concept (or all concepts in a specific semantic resource) or entirely remove it from the visualization. There are two ways to do this. If you want to grey out a single concept, you can click the light-blue arrow beneath any concept in visualization and select Dim Node. If you want to grey out multiple concepts, remove one or more concepts, or if you want to redisplay a greyed out concept, open the <a href="#controldisplayconcepts">Semantic resources and Concepts Displayed</a> section of the tools menu.
</p>
<ul><li><h2>
<a id="changedisplayconcepts" name="changedisplayconcepts" class="anchor" href="#changedisplayconcepts" aria-hidden="true"></a>Changing how concepts are displayed</h2></li></ul>
<p align="justify">When visualizing semantic resource information, you can adjust how concepts are displayed from the tools menu. To open the tools menu, click Menu in the upper-right corner of your visualization.
</p>
<ul><li><h2>
<a id="layouts" name="layouts" class="anchor" href="#layouts" aria-hidden="true"></a>Layouts</h2></li></ul>
<p align="justify">You can adjust the style of graph used to optimize the display of your visualization and to make it easier to view related information. The Layouts portion of the tools menu displays six different layouts:
</p>
<div align="justify">
<ol>
<li><b>Center Layout</b>: this layout centers the concept that you used to start the visualization and positions all other concepts around it.</li>
<li><b>Circle Layout</b>: this layout displays the concepts in a circle.
<li><b>Vertical Layout</b>: this layout displays the concepts and child/parent relationships organized vertically.
<li><b>Horizontal Layout</b>: this layout displays the concepts and child/parent relationships organized horizontally.
<li><b>Force-Directed Layout</b>: this layout positions the concepts so that all the edges are of more or less equal length and with as few crossing edges as possible. Use the Force-Directed Layout when working with clusters of data to optimize the display of related groups of information.
<li><b>Radial Layout</b>: this layout displays the concepts outwards radially according to their hierarchy in the tree.
</ol>
</div>
<ul><li><h2>
<a id="adjustdisplayedge" name="adjustdisplayedge" class="anchor" href="#adjustdisplayedge" aria-hidden="true"></a>Adjusting the display of edges between concepts</h2></li></ul>
<p align="justify">The relationships among concepts are displayed as edges between nodes. By default, the most basic directional relationships (parent/child relationships) are identified by a solid navy-blue line with an arrow pointing to the child concept. Mappings are identified by a solid light-grey line. However, EcoPortal will display any other types of relationships defined by the semantic resource. If desired, you can change the colors used by the various types of edges. You can also temporarily filter (remove) certain edge types from your visualization: this may be useful when working with a complex visualization.<br/> To change the color of an edge type, open the <b>Edge Types Displayed</b> section of the tools menu. This section displays all the different edge types used in your visualization. Click the line associated with the desired edge and a color pallet will open where you can select a new color. Once you have selected a color, click the Choose button at the bottom of the palette and the color will be applied to the visualization.<br/>To filter an edge type in your visualization, open the <b>Edge Types Displayed</b> section of the tools menu and clear the desired check box. This will remove all lines associated with that type of edge from the visualization. To add them back in, reselect the check box.
</p>

<ul><li><h2>
<a id="controldisplayconcepts" name="controldisplayconcepts" class="anchor" href="#controldisplayconcepts" aria-hidden="true"></a>Controlling the display of concepts and semantic resources</h2></li></ul>
<p align="justify"> You can grey out multiple concepts or remove one or more concepts from a visualization. To do this, open the Semantic resources and Concepts Displayed section of the tools menu. This section displays all the semantic resources used in your visualization: each concept displayed is listed under the name of its semantic resource. When working with large numbers of concepts, use the <b>Plus (+)</b> and <b>Minus (-)</b> icons to expand or condense each semantic resource.
<br/>To grey out an item, clear the check box. That item will be greyed out in your visualization. To redisplay a greyed out concept or semantic resource, reselect the check box.<br/>If you would like to remove the item fully, after clearing the check box, click the <b>X</b> in the upper-right corner of the Semantic resources and Concepts Displayed section of the tools menu. This removes the concepts from the visualization—you can use the Undo tool to revert this change.
</p>

<ul><li><h2>
<a id="worknodeexpansion" name="worknodeexpansion" class="anchor" href="#worknodeexpansion" aria-hidden="true"></a>Working with node expansions</h2></li></ul>
<p align="justify">Each time you expand a concept or display mappings, EcoPortal treats this as an Expansion Set. The tools menu contains filtering options for working with Expansion Sets so that you can easily reduce or increase the complexity of visualization without having to manually adjust the display of multiple nodes.<br/>
To view the Expansion Sets in your visualization, open the <b>Node Expansions Displayed section</b> of the tools menu. This section displays all the Expansion Sets generated as you work with your visualization. Under each set is a list of all the concepts affected by that change: use the <b>Plus (+)</b> and <b>Minus (-)</b> icons to expand or condense each set. To grey out a concept or an entire Expansion Set, clear the desired check box. To redisplay a greyed out item, reselect the check box.
</p>

<ul><li><h2>
<a id="sharesave" name="sharesave" class="anchor" href="#sharesave" aria-hidden="true"></a>Sharing and saving visualizations</h2></li></ul>
<p align="justify">EcoPortal provides two options for sharing or saving a fully-formed visualization: you can send a digital image (screenshot) to anyone with a computer, or you can export a visualization to another EcoPortal user. To take a screenshot, click the <b>Screenshot</b> button in the upper-right corner of your visualization. You will be presented with options to save the image to your computer. To export a visualization to another EcoPortal user, open the Sharing section of the tools menu. Click the <b>Export</b> button and copy the specially-formatted text. You can then paste the text into an email. To import a visualization, open the <b>Sharing</b> section of the tools menu. Click the Import button, paste the specially-formatted text and click <b>Apply</b> The visualization will load in EcoPortal where you can view it as is or start manipulating it.
</p>

<ul><li><h2>
<a id="viewmappings" name="viewmappings" class="anchor" href="#viewmappings" aria-hidden="true"></a>Viewing an overview of the mappings to a Semantic Resource</h2></li></ul>
<p align="justify">You can visualize a summary of semantic resources mapped to a specified semantic resource by clicking the <b>Mappings</b> tab from the EcoPortal Home page.
Semantic resource nodes are displayed as two circles, with the inner circle representing the number of concepts mapped to the central semantic resource, and the outer circle representing the total number of concepts. You can use the slider to control the display of mapped semantic resources based on the total number of mapped nodes. You can hover over a node to display key information about the semantic resource, including the percentage of the semantic resource that is mapped with the specified semantic resource on the Mappings page.
</p>

<ul><li><h2>
Semantic Resource Metrics in Ecoportal</h2></li></ul>
<p align="justify">This section describes the metrics that EcoPortal calculates for the semantic resources in its repository. EcoPortal calculates metrics when the semantic resource is uploaded and will store them as part of the <a href="https://github.com/lifewatch-eric/documentation/wiki/Publishing-Semantic-Resources#bioportal-metadata"><b>BioPortal Ontology Metadata</b></a>. There are two groups of metrics:
</p>
<ul>
<li><b>Statistical</b> metrics;</li>
<li><b>Quality-control</b> and <b>quality-assurance</b> metrics.
</ul>
<p align="justify">Some metrics are meaningful only for semantic resources in a specific representation language (e.g., there are no individuals to count in the ontologies in <b>OBO</b> format). 
</p>
<h3><b>Statistical Metrics</b></h3>
<p align="justify">We calculate the following statistics on each semantic resource in EcoPortal:</p>
<div align="justify">
<ul>
<li><b>number of classes</b>: the number of named (not anonymous) classes in the semantic resource;</li>
<li><b>number of properties</b>: the number of properties or slots in the semantic resource;</li>
<li><b>number of individuals</b>: the number of individuals in the semantic resource;</li>
<li><b>maximum depth</b>: the maximum depth of the hierarchy tree:
<ul><li>for <b>OWL</b>, <b>RDFS</b>, <b>Protege</b>, and <b>RRF</b> ontologies, we consider only the "is-a" relationship as a hierarchical relationship;</li>
<li>for <b>OBO</b> format ontologies, we consider the following relationships as hierarchical relationships: "is-a", "has-part", "inverse" of "develops-from".</li></ul></li>
<li><b>average number of siblings</b>: the average number of siblings at one level in the tree;</li>
<li><b>maximum number of siblings</b>: the maximum number of siblings in the semantic resource.</li>
</ul>
</div>

<h3><b>Quality-Control and Quality-Assurance Metrics</b></h3>
<p align="justify">We calculate the following metrics that may give some indication of the quality of the semantic resource and help semantic resource authors improve the quality. To improve their usefulness, we limit the size of lists for any one of these metrics to 200. Semantic resources with more than 200 classes in a category will still have the total number of classes in that category counted, but no list will be available.
</p>
<div align="justify">
<ul>
<li><b>classes with only one subclass</b>: a list of classes that have only one subclass in the is-a hierarchy. While technically there is no problem in having only one subclass, this situation often indicates that either the hierarchy is under-specified, or the distinction between the class and the subclass is not appropriate;</li>
<li><b>classes with more than 25 subclasses</b>: a list of classes that have more than direct subclasses. A class that has more than 25 subclasses is a candidate for additional distinctions and categorization are needed;</li>
<li><b>classes with no definition</b>: a list of classes that have no value for the definition property. For ontologies in <b>OBO</b> and <b>RRF</b> formats, the property for definition is part of the language. For <b>OWL</b> ontologies, the authors specify this property as part of the ontology metadata (the default is "skos:definition").</li>
</ul>
</div>

<h3><b>Metrics computation and semantic resource metadata</b></h3>
<p align="justify"> When EcoPortal loads and parses a version of a semantic resource, it then starts a process that calculates the metrics and stores the values as part of the metadata about that semantic resource version.
<br/>
Metric generation relies on the following information being specified in the <b>BioPortal ontology metadata</b>:</p>
<div align="justify">
<ul>
<li><b>For OBO and RRF ontologies</b>:
   <ul><li>property used to specify the authors of a class</li></ul></li>
<li><b>For OWL ontologies</b>:
   <ul><li>property used to specify preferred name (default "rdfs:label", and if not specified, then "rdf:ID");</li>
<li>property used to specify synonyms (default "skos:altLabel");</li>
<li>property used to specify the definition of a class (default "skos:definition");</li>
<li>property used to specify the author of a class (default `dc:creator`)</li></ul></li></ul></div>

<h3><b>Representing metrics </b></h3>
<p align="justify">The metrics in EcoPortal are stored as part of the <b>BioPortal ontology metadata</b>. Specifically, each instance of the "OMV:Ontology" class, which describes the metadata about a single semantic resource version, has a number of properties that store the metrics. Some of these properties are imported from the <b>Ontology Metadata Vocabulary</b>, OMV (the "omv:" prefix) and the rest are defined locally in the <b>BioPortal Metadata Ontology</b> (the metrics: prefix). These properties include:
</p>
<div align="justify">
<ul>
<li>OMV:numberOfClasses</li>
<li>OMV:numberOfProperties</li>
<li>OMV:numberOfAxioms</li>
<li>OMV:numberOfIndividuals</li>
<li>metrics:averageNumberOfSiblings</li>
<li>metrics:maximumNumberOfSiblings</li>
<li>metrics:classesWithNoDocumentation</li>
<li>metrics:maximumDepth</li>
<li>metrics:preferredMaximumSubclassLimit</li>
<li>metrics:classesWithSingleSubclass</li>
<li>metrics:classesWithNoAuthor</li>
<li>metrics:classesWithMoreThanXSubclasses</li>
<li>metrics:classesWithMoreThanOnePropertyValueForPropertyWithUniqueValue</li>
</ul></div>

<h3><b>Accessing metrics </b></h3>
<p align="justify"> EcoPortal users will be able to access semantic resource metrics in two ways:</p>
<div align="justify">
<ul>
<li>through the EcoPortal user interface, as part of the <a href="http://ecoportal.lifewatchitaly.eu/ontologies/FISHTRAITS">Semantic resource Details tab</a></li>
<li>through a dedicated <b>REST</b> service that returns a <b>JSON</b></li>
</ul></div>

<h3><b>REST service access </b></h3>
<p align="justify"> Applications can use the following <b>REST</b> service to access metrics information for a specific semantic resource version.  
<br/>
Example: http://ecoportal.lifewatchitaly.eu:8080/ontologies/FISHTRAITS/metrics?apikey=YourAPIKey  
<br/> 
The service returns a <b>JSON</b> that contains the version id for the semantic resource and the values for the metrics that have values computed for them:  
</p>

        json
        {
         "id": "http://193.204.79.110:8080/ontologies/FISHTRAITS/submissions/1/metrics",
         "classes": 2,
         "individuals": 220,
         "created": "2019-05-27T07:00:40-07:00",
         "properties": 0,
         "maxDepth": 0,
         "maxChildCount": 2,
         "averageChildCount": 2,
         "classesWithOneChild": 0,
         "classesWithMoreThan25Children": 0,
         "classesWithNoDefinition": 2,
         "submission": [
                "http://193.204.79.110:8080/ontologies/FISHTRAITS/submissions/1"
         ],
        "@id": "http://193.204.79.110:8080/ontologies/FISHTRAITS/submissions/1/metrics",
        "@type": "http://data.bioontology.org/metadata/Metrics",
        "links": {
                "ontology": "http://193.204.79.110:8080/ontologies/FISHTRAITS",
                "submission": "http://193.204.79.110:8080/ontologies/FISHTRAITS/submissions/1",
        "@context": {
                "ontology": "http://data.bioontology.org/metadata/Ontology",
                "submission": "http://data.bioontology.org/metadata/OntologySubmission"
          }
        },
        "@context": {
                "@vocab": "http://data.bioontology.org/metadata/"
         }
        }
        
<p align="justify"> If a given semantic resource has more than 200 classes identified for any single metric, then that metric will provide a parsable error message in place of the class list. Two statuses are available:</p>
<div>
<ul><li><b>limitpassed</b>: signifies that the 200 class limit was reached and passed, presents this error followed by the total number of classes in the semantic resource that matches this metric;</li>
<li><b>alltriggered</b>: every class in the semantic resource matched this metric. </li>
</ul></div>
     
<ul><li><h2>
<a id="search" name="search" class="anchor" href="#search" aria-hidden="true"></a>Search</h2></li></ul>
<p align="justify">Enter text and find terms across multiple terminologies that contain this text. The names, ids, synonyms, properties for a term are searched for matches to the entered text, and the best match (only) from each semantic resource is displayed.
<br/>
<b>To find a term in any semantic resources</b> enter the name of the term in the search box and simply hit the <b>Search button</b>. The system looks for matches in the term name, synonyms, term ids, and in property values. You can filter the returned values by semantic resource or by the type of match by selecting one of the filter links in the output table. If you want to search only in a <b>subset of semantic resources</b> you can specify the desired semantic resources in the Semantic Resources box. (Note that it is no faster to search a subset than to search all semantic resources.) Simply type the semantic resource name or acronym to choose the desired semantic resource. You can also select a set of semantic resources from a list of all semantic resources using the “select from list” link.
<br/>
Note that, for performance reasons, only the top 100 matches (that is, matched semantic resources) are returned. If one or more semantic resources are specified in the Semantic Resource box, all matches are returned.
<br/>
To search programmatically see our <a href="http://ecoportal.lifewatch.eu:8080/documentation#nav_search">Search REST API documentation</a>.
</p>

<ul><li><h2>
<a id="resourceindex" name="resourceindex" class="anchor" href="#resourceindex" aria-hidden="true"></a>Resource Index</h2></li></ul>
<p align="justify">The resource index is a pre-calculated set of annotations of selected biomedical resources. We have used the Annotator web service to annotate these resources with all terms in all semantic resources in EcoPortal. To retrieve records annotated with a specific semantic resource term, select the term in the search box and press the "Search" button.
<br/>
<b>To access annotations for resources programmatically</b>, please see our <a href="https://www.bioontology.org/wiki/Resource_Index_REST_Web_Service_User_Guide#Resources_Service">Resource Index REST API documentation</a>.
<br/>
Further information on semantic resource-based search and mining of biomedical resources is available in:
</p>
<div align="justify">
<ul>
<li><a href="https://www.ncbi.nlm.nih.gov/pubmed/21918645">Jonquet et al Web Semant. 2011 Sep 1</a>;</li>
<li><a href="https://www.ncbi.nlm.nih.gov/pubmed/21550421">LePendu et al J Biomed Inform. 2011 Dec</a>;</li>
<li><a href="https://www.ncbi.nlm.nih.gov/pubmed/22494789">Liu et al J Am Med Inform Assoc. 2012 Apr 11</a>;</li>
</ul></div>
<p align="justify">If you know of a publicly available ecological resource that you would like to see in the Resource Index please send a request to include it to service.centre@lifewatch.eu.
</p>

<ul><li><h2>
<a id="mappings" name="mappings" class="anchor" href="#mappings" aria-hidden="true"></a>Mappings</h2></li></ul>
<p align="justify"> Mappings are associations between two or more terms in different semantic resources. This association typically, but not always, represents a degree of similarity between the terms. The author of the mapping defines the semantics of a particular mapping. It is also usual for a mapping to be bi-directional, but again, this is not required.  
<br/>
To <b>browse mappings</b> for an semantic resource, select the semantic resource from the drop-down list. You will then see a table showing all semantic resources for which at least one mapping exists between that semantic resource and the semantic resource you selected. Select an semantic resource from this table to browse the mappings between the two semantic resources.
<br/>
To <b>access mappings programmatically</b>, please see our <a href="http://ecoportal.lifewatch.eu:8080/documentation#Mapping">Mappings REST API documentation</a>.
<br/>
The following subsections show the mapping sources and common relationships in EcoPortal, with examples of different mappings already existing in EcoPortal.
</p>

<ul><li><h2>
<a id="mappingsources" name="mappingsources" class="anchor" href="#mappingsources" aria-hidden="true"></a>Mapping Sources</h2></li>
<ul>
<li><a href="https://www.bioontology.org/">The National Center for Biomedical Ontology (NCBO)</a></li>
<ul>
<li><b>NCBO lexical mapping (loom)</b>: mappings were generated by the <b>LOOM algorithm</b> automatically based on close lexical match between preferred names of terms or a preferred name and a synonym. The lexical match involves removing white-space and punctuation from labels. Any labels with no more than 3 characters are excluded. These mappings are represented by the mapping relationship "skos:closeMatch".</li>
<li><b>NCBO Identical URI (loom)</b>: mapping for terms with the same URI from different semantic resources. These mappings are represented by the mapping relationship "skos:exactMatch".</li>
</ul>
<li><a href="https://www.nlm.nih.gov/research/umls/">Unified Medical Language System (UMLS)</a></li>
<ul>
<li><b>NLM UMLS (CUI)</b>: mappings between terms from different semantic resources that were created automatically, linking terms with the same UMLS concept unique identifier (CUI). The CUIs are assigned to terms in the UMLS by editors at the NLM. These mappings are represented by the mapping relationship "skos:closeMatch".</li>
<li><b>NLM UMLS (MRMAP)</b>: ,appings between terms from the UMLS MRMAP.RRF data.  These mappings are represented by the mapping relationship "skos:closeMatch".</li>
</ul>
<li><a href="http://obofoundry.org/">The Open Biological and Biomedical Ontologies (OBO)</a></li>
<ul>
<li><b>OBO xref</b>: mappings between semantic resource terms related by an OBO xref property. These mappings are represented by the mapping relationship "skos:relatedMatch". See also <a href="http://obofoundry.org/index.cgi?show=mappings">OBO mappings</a>.</li>
</ul></ul></div>

<ul><li><h2>
<a id="mappingrelationships" name="mappingrelationships" class="anchor" href="#mappingrelationships" aria-hidden="true"></a>Mapping Relationships</h2></li>
<p align="justify">There are mappings of the following types in EcoPortal:</p>
<div align="justify">
<ul><li><b>identical</b>, the same:<a href="https://www.w3.org/2002/07/owl#sameAs/">owl:sameAs</a></li>
<ul><li><b>Definition</b> (from <a href="https://www.w3.org/TR/owl-ref/#sameAs-def">OWL</a>): "owl:sameAs" is used to state that two URI references refer to the same individual</li></ul>
<li><b>related</b> (but not necessarily similar):<a href="https://www.w3.org/2000/01/rdf-schema#seeAlso">rdfs:seeAlso</a></li>
<ul><li><b>Definition</b> (from <a href="https://www.w3.org/TR/2000/CR-rdf-schema-20000327/#s2.3.4">RDFS</a>): the property "rdfs:seeAlso" specifies a resource that might provide additional information about the subject resource.</li></ul>
<li><b>related match</b>:<a href="https://www.w3.org/2004/02/skos/core#relatedMatch">skos:relatedMatch</a></li>
<ul>
<li><b>Definition</b> (from <a href="https://www.w3.org/TR/skos-reference/#mapping">SKOS-REFERENCE</a>): the property "skos:relatedMatch" is used to state an associative mapping link between two concepts; "skos:relatedMatch" is a sub-property of "skos:mappingRelation".</li>
<li><b>Symmetry</b> "skos:relatedMatch" is an instance of "owl:SymmetricProperty"; for bidirectional mappings between "<conceptA>" and "<conceptB>" that are "rdf:type skos:Concept":
<br/>"<conceptA> skos:relatedMatch <conceptB>"
<br/>"<conceptB> skos:relatedMatch <conceptA>"
</li>
</ul>

<li><b>close match</b>:<a href="https://www.w3.org/2004/02/skos/#closeMatch">skos:closeMatch</a></li>
<ul>
<li><b>Definition</b> (from <a href="https://www.w3.org/TR/skos-reference/#mapping">SKOS-REFERENCE</a>): the property "skos:closeMatch" is used to link two concepts that are sufficiently similar that they can be used interchangeably in some information retrieval applications. In order to avoid the possibility of "compound errors" when combining mappings across more than two concept schemes, "skos:closeMatch" is not declared to be a transitive property. The "skos:closeMatch" is a sub-property of "skos:mappingRelation".</li>
<li><b>Symmetry</b> "skos:closeMatch" is an instance of "owl:SymmetricProperty"; for bidirectional mappings between "<conceptA>" and "<conceptB>" that are "rdf:type skos:Concept":
<br/>"<conceptA> skos:closeMatch <conceptB>"
<br/>"<conceptB> skos:closeMatch <conceptA>"
</li>
</ul>

<li><b>exact match</b>:<a href="https://www.w3.org/2004/02/skos/#exactMatch">skos:exactMatch</a></li>
<ul>
<li><b>Definition</b> (from <a href="https://www.w3.org/TR/skos-reference/#mapping">SKOS-REFERENCE</a>): the property "skos:exactMatch" is used to link two concepts, indicating a high degree of confidence that the concepts can be used interchangeably across a wide range of information retrieval applications. The "skos:exactMatch" it is a sub-property of "skos:closeMatch" and, in addition, it is an instance of "owl:TransitiveProperty". Also, "skos:exactMatch" is disjoint with each of the properties "skos:relatedMatch", "skos:broadMatch" and "skos:narrowMatch".</li>
<li><b>Symmetry</b> "skos:exactMatch" is an instance of "owl:SymmetricProperty"; for bidirectional mappings between "<conceptA>" and "<conceptB>" that are "rdf:type skos:Concept":
<br/>"<conceptA> skos:exactMatch <conceptB>"
<br/>"<conceptB> skos:exactMatch <conceptA>"
</li>
</ul>
</div>

<ul><li><h2>
<a id="recommender" name="recommender" class="anchor" href="#recommender" aria-hidden="true"></a>Recommender</h2></li>
<p align="justify">The Recommender takes as input a text or a list of keywords and suggests appropriate semantic resources for it. The semantic resource ranking algorithm used by the Recommender evaluates the adequacy of each semantic resource to the input using a combination of four evaluation criteria:</p>
<div align="justify"><ul>
<li><b>Coverage</b>: at what extent the semantic resource represents the input? The Recommender invokes the NCBO Annotator service to obtain all the annotations for the input and then uses those annotations to compute a coverage score for each semantic resource.</li>
<li><b>Acceptance</b>: how well-known and trusted is the semantic resource by the ecological community? The number of visits to the semantic resource page in EcoPortal and the presence or absence of the semantic resource in UMLS are used to compute an acceptance score for each semantic resource.</li>
<li><b>Detail of knowledge</b>: what is the level of detail provided by the semantic resource for the input data? It is computed using the number of definitions, synonyms and properties of the semantic resource classes that cover the input data.</li>
<li><b>Specialization</b>: how specialized is the semantic resource to the input data’s domain? It is calculated using the number and type of the annotations done with the semantic resource and the position of each annotated class in the semantic resource hierarchy. The result is normalized by the size of the semantic resource, in order to identify small semantic resources that are specialized to the input data.</li>
</ul></div>
<br/>
<p align="justify">For each of these four criteria, a score is computed. Then, the scores obtained are weighted and aggregated into a final score for the semantic resource. The default weights used to aggregate the scores can be changed at the advanced options section.
<br/>
Note that besides the output of the semantic resource, which returns a ranked list of semantic resources, the Recommender also has an semantic resource sets output, which allows to find those semantic resource sets that improve the coverage provided by individual semantic resources.
<br/>
To retrieve semantic resource recommendations programmatically, please see our <a href="http://ecoportal.lifewatch.eu:8080/documentation#nav_recommender" target="_blank">Ontology Recommender REST API documentation</a>.
<br/>
To cite the NCBO Ontology Recommender, please use: <a href="https://jbiomedsem.biomedcentral.com/articles/10.1186/s13326-017-0128-y" target="_blank">Martínez-Romero, M., Jonquet, C., O’Connor, M. J., Graybeal, J., Pazos, A., Musen, M. A. (2017). NCBO Ontology Recommender 2.0: An Enhanced Approach For Biomedical Ontology Recommendation. Journal of Biomedical Semantics, 8(21), 1-22</a>
</p>
</ul>
<ul><li><h2>
<a id="annotator" name="annotator" class="anchor" href="#annotator" aria-hidden="true"></a>Annotator</h2></li>
<p align="justify">To <b>generate annotations</b> for text, simply enter text in the box and press the submit button. The system matches words in the text to terms in semantic resources by doing an exact string comparison (a “direct” match) between the text and semantic resource term names, synonyms, and ids.
<br/>
In addition to the direct matches, the user may <b>expand the set of matches</b> by including matches from mapped terms and from hierarchical expansion. For most semantic resources (OWL and UMLS RRF) the system performs the hierarchical expansion on the superclass (“is-a”) relationship. For OBO semantic resources the hierarchical expansion also includes the part-of relationship. You use the “number of levels” field to control the number of levels up the hierarchy for which the system will return terms for a given match.
<br/>
To generate annotations programmatically see the <a href="http://ecoportal.lifewatch.eu:8080/documentation#nav_annotator" target="_blank">REST API documentation</a>.
<br/>
Further information about the workings of the Annotator is available at <a href="https://www.ncbi.nlm.nih.gov/pubmed/19761568" target="_blank">Shah et al BMC Bioinformatics. 2009 Sep 17;10 Suppl 9:S14 </a>
</p>
</ul>
<ul><li><h2>
<a id="projects" name="projects" class="anchor" href="#projects" aria-hidden="true"></a>Projects</h2></li>
<p align="justify">This page shows selected projects which make use of EcoPortal technology. To add your project to this list press the "Create New Project" button. You must be logged in to EcoPortal to create a new project. 
</p>
</ul>
<ul><li><h2>
<a id="vocbench" name="vocbench" class="anchor" href="#vocbench" aria-hidden="true"></a>Vocbench</h2></li>
<p align="justify">Vocbench is a web-based, multilingual, collaborative development platform for managing <a href="https://www.w3.org/TR/owl2-overview/" target="_blank">OWL</a> ontologies, <a href="https://www.w3.org/TR/skos-reference/" target="_blank">SKOS</a>(/[<a href="https://www.w3.org/TR/skos-reference/skos-xl.html/" target="_blank">XL</a>) thesauri, <a href="https://www.w3.org/2016/05/ontolex/" target="_blank">Ontolex-lemon</a> lexicons and generic RDF datasets.
<br/>
Designed to meet the needs of semantic web and linked data environments, VocBench development has also been driven by the feedback gathered from a <a href="http://vocbench.uniroma2.it/support/community.jsf" target="_blank">community of users</a> made of public organizations, companies and independent users looking for open source solutions for maintaining their ontologies, thesauri, code lists and authority resources.
<br/>
 VocBench business and data access layers are realized by <a href="http://semanticturkey.uniroma2.it/" target="_blank">Semantic Turkey</a>, an open-source platform for Knowledge Acquisition and Management realized by the <a href="http://art.uniroma2.it/" target="_blank">ART Research Group</a> at the <a href="http://www.uniroma2.it/" target="_blank">University of Rome Tor Vergata</a>].
EcoPortal uses Vocbench as an editor for its resources with a customized version (v.8.0.2-beta.0).
<br/>
The "VocBench tool" is present in the portal within the NavBar "Tool" menu.
<br/>
The official documentation of VocBench can be consulted at the following <a href="http://vocbench.uniroma2.it/doc/" target="_blank">link</a>.
For a detailed description of the VocBench version for EcoPortal, please refer to the following <a href="https://github.com/lifewatch-eric/documentation/wiki/Creating-and-Editing-Semantic-Resources" target="_blank">page</a>.
<br/>
<b>Note</b>: At this moment it is not possible to make a single registration on EcoPortal and VocBench for now you have to register for both services. Improvement in <a href="https://ontoportal.org/ontoportal-virtual-appliance-release-3-0-is-here/" target="_blank">OntoPortal3.0</a>.
</p>
</ul>
  

  <a name="loginvb"/>

  * ### Login VocBench EcoPortal

      Login VocBench EcoPortal: [link](http://vocbench.lifewatchitaly.eu/)

   <a name="registrationvb"/>

   * ### Registration VocBench EcoPortal

       Registration VocBench EcoPortal: [link](https://vocbench.lifewatchitaly.eu/vocbench3/#/Registration/0)

