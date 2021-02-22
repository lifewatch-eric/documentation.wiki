***

> - [How to publish?](#howtopublish)
>   * [Submitting a Semantic Resource](#submitresource)  
>   * [EcoPortal Metadata](#ecoportalmetadata)   
> - [How to update?](#howtoupdate)  
>   * [Updating existing Semantic Resource](#updateresource)  
>   * [Updating Metadata for your submission](#updatemetadata)   
>   * [Update Semantic Resource settings](#updatesettings)

***

<a name="howtopublish"/>

# How to publish?


<a name="submitresource"/>

* ## Submitting a Semantic Resource 

<p align="justify">In order to submit a semantic resource, you need to sign up for an account at the EcoPortal website:</p>
<div align ="justify">
<ul>
<li>Login EcoPortal: <a href="http://ecoportal.lifewatchitaly.eu/login?redirect=http%3A%2F%2Fecoportal.lifewatchitaly.eu%2F" target="_blank">link</a></li>
<li>Registration EcoPortal: <a href="http://ecoportal.lifewatchitaly.eu/accounts/new" target="_blank">link</a></li>
</ul>
</div>   
<p align="justify">Once you have an account and are logged in, navigate to the Browse page: <a href="http://ecoportal.lifewatchitaly.eu/ontologies" target="_blank">http://ecoportal.lifewatchitaly.eu/ontologies</a> and click the <a href="http://ecoportal.lifewatchitaly.eu/ontologies/new">Submit New Ontology </a>button. 
<br/>
In the resulting form, you will be asked to fill out some <a href="#ecoportalmetadata">metadata</a> about your semantic resource, e.g., name, acronym, etc. If you do not want the public to see your semantic resource, you can specify it as private, then indicate what accounts should have access to it.
<br/>
Once you have ve filled out the form, click the "Create ontology" button. This will create the semantic resource summary page for your semantic resource. Note that so far you are only describing the semantic resource in general terms, not submitting a specific file. Finally on the summary page, you can click the "Add submission” link. This new submission form is where you will be able to specify your semantic resource file, as well as things like the description of this update, the version number, and so on.
<br/>
Once you have created the semantic resource submission, usually right away you can access its basic information and possibly its classes, if there are not too many of them. More detailed indexing takes place asynchronously, often scheduled at night. All of that should be finished by the next day (Pacific Time); if not, send an email to the support list.
</p>

<a name="ecoportalmetadata"/>

* ## EcoPortal Metadata
<p align="justify">This document outlines the design of the metadata representation in <b>EcoPortal</b>. The metadata includes the description of the semantic resource themselves (and their versions), mappings, reviews, marginal notes, projects, and users. The document describes the requirements for metadata presentation, the architecture and the details of implementing this architecture and accessing it in EcoPortal.    
<br/>
<b>Note</b>: EcoPortal, being a customization of <a href="https://www.bioontology.org/wiki/Category:NCBO_Virtual_Appliance" target="_blank">OntoPortal</7a>, uses as metadata schema those belonging to BioPortal available at the following <a href="https://www.bioontology.org/wiki/BioPortal_Metadata" target="_blank">link</a>, moreover other metadata have been added in order to use them for <a href="https://datacite.org/" target="_blank">DATACITE</a> which will be described in detail in the EcoPortal Metadata section.
<br/>
We have implemented significant changes (compared to <b>NCBO BioPortal</b> in terms of metadata for publishing semantic resources.  
In <b>EcoPortal</b> we have extended the <a href="https://www.bioontology.org/wiki/BioPortal_Metadata" target="_blank">BioPortal Metadata</a> set with <a href="https://schema.datacite.org/" target="_blank">DataCite Metadata Schema</a>. We preferred to integrate only the metadata necessary to obtain the <a href="https://www.doi.org/" target="_blank">DOI (Digital object identifier)</a>, that is a unique identifier in the world that allows to identify any digital resource whatever it is.
<br/>
The <a href="https://schema.datacite.org/meta/kernel-4.3/" target="_blank">DataCite Metadata Schema 4.3 Released on August 16, 2019</a> has been integrated into EcoPortal. The minimum set of metadata required to obtain the <b>DOI</b> is as follows: 
</p> 
  <table>
         <tr>
          <th>ID</th>
          <th>Property</th>
          <th>Description</th>
         </tr>
         <tr>
          <td>
              1
          </td>
          <td>
             <code>Identifier</code>
          </td>
          <td>
             With mandatory type sub-property (* mandatory only in case of update of the metadata linked to a resource having a <b>DOI</b> already registered on the <a href="https://datacite.org/">Datacite portal</a>)
          </td>
        </tr>
        <tr>
          <td>
              2
          </td>
          <td>
             <code>Creator</code>
          </td>
          <td>
             With optional given name, family name, name identifier and affiliation sub-properties
          </td>
        </tr>
        <tr>
          <td>
              3
          </td>
          <td>
             <code>Title</code>
          </td>
          <td>
             With optional type sub-properties
          </td>
        </tr>
        <tr>
          <td>
              4
          </td>
          <td>
             <code>Publisher</code>
          </td>
          <td>
          </td>
        </tr>
        <tr>
          <td>
              5
          </td>
          <td>
             <code>PublicationYear</code>
          </td>
          <td>
          </td>
        </tr>
        <tr>
          <td>
              10
          </td>
          <td>
             <code>ResourceType</code>
          </td>
          <td>
             With mandatory general type description subproperty
          </td>
         </tr>
  </table>  

<p align="justify">Some of the above properties have sub-attributes. All the properties and sub-properties integrated into <b>EcoPortal</b> are listed below.  
<br/><b>Note</b>: The fourth column, Cardinality, indicates cardinality/quantity constraints for the properties as follows: 
</p>
<ul>
<li>0-&#8734; = optional and repeatable</li>
<li>0-1 = optional, but not repeatable</li>
<li>1-&#8734; = required and repeatable</li>
<li>1 = required, but not repeatable </li>
</ul> 

  <table>
    <tr>
       <th colspan="3" scope="colgroup">ID</th>
       <th>Property</th>
       <th>Description</th>
       <th>Cardinality</th>
       <th>Information Provider</th>
       <th>Allowed values, examples, other constraints</th>
    </tr>
    <tr>
       <td>
          <a name="id_1"/>1
       </td>
       <td></td>
       <td></td>
       <td nowrap="nowrap">
          <code>Identifier</code>
       </td>
       <td>
          The Identifier is a unique string that identifies a resource.
       </td>
       <td align="center">
          1
       </td>
       <td>
          User/System
       </td>
       <td>
          DOI (Digital Object Identifier) registered by a Digital Object Identifier System (e.g. DataCite, Zenodo, Dryad….) and it must be provided by user. Format should be “10.1234/foo”. If the semantic resource doesn't have a DOI, the system <b>EcoPortal</b> will provide it at the end of the publication process.
       </td>
    </tr>
    <tr>
       <td></td>
       <td><a name="id_1.1"/>1.1</td>
       <td></td>
       <td nowrap="nowrap">
          <code>identifier type</code>
       </td>
       <td>
          The type of Identifier
       </td>
       <td align="center">
          1
       </td>
       <td>
          System
       </td>
       <td>
          Controlled List Value: DOI
       </td>
    </tr>
    <tr>
       <td>
          <a name="id_2"/>2
       </td>
       <td></td>
       <td></td>
       <td nowrap="nowrap">
          <code>Creator</code>
       </td>
       <td>
          The main researchers/institution/organization involved in producing the resource, in priority order.
       </td>
       <td align="center">
          1..&#8734;
       </td>
       <td>
          User/System
       </td>
       <td>
          May be a corporate/institutional or personal name. This information is mandatory and it must be provided by user if the creatorIdentifier is not provided. Note: DataCite infrastructure supports up to 8000-10000 names. For name lists above that size, consider attribution via linking to the related metadata.
       </td>
    </tr>
    <tr>
       <td></td>
       <td><a name="id_2.1"/>2.1</td>
       <td></td>
       <td nowrap="nowrap">
          <code>creatorName</code>
       </td>
       <td>
          The full name of the creator.
       </td>
       <td align="center">
          1
       </td>
       <td>
          User/System
       </td>
       <td>
          This information is optional and it must be provided by user if the creatorIdentifier is not provided. Examples: Charpy, Antoine; Jemison, Mae. The personal name format should be: family, given. Non-roman names may be transliterated according to the ALA-LC schemes.
       </td>
    </tr>
    <tr>
       <td></td>
       <td></td>
       <td><a name="id_2.1.1"/>2.1.1</td>
       <td nowrap="nowrap">
          <code>nameType</code>
       </td>
       <td>
       </td>
       <td align="center">
          0..1
       </td>
       <td>
          User/System
       </td>
       <td>
          Controlled List Values: Organizational, Personal (default)
       </td>
    </tr>
    <tr>
       <td></td>
       <td><a name="id_2.2"/>2.2</td>
       <td></td>
       <td nowrap="nowrap">
          <code>givenName</code>
       </td>
       <td>The personal or first name of the creator.
       </td>
       <td align="center">
          0..1
       </td>
       <td>
          User/System
       </td>
       <td>This information is optional and it must be provided by user if the creatorIdentifier is not provided. Examples based on the 2.1 names: Antoine; Mae.
       </td>
    </tr>
    <tr>
       <td></td>
       <td><a name="id_2.3"/>2.3</td>
       <td></td>
       <td nowrap="nowrap">
          <code>familyName</code>
       </td>
       <td>The surname or last name of the creator.
       </td>
       <td align="center">
          0..1
       </td>
       <td>
          User/System
       </td>
       <td>
          This information is optional and it must be provided by user if the creatorIdentifier is not provided.Examples based on the 2.1 names: Charpy; Jemison.
       </td>
    </tr>
    <tr>
       <td></td>
       <td><a name="id_2.4"/>2.4</td>
       <td></td>
       <td nowrap="nowrap">
          <code>nameIdentifier</code>
       </td>
       <td>Uniquely identifies an individual or legal entity, according to various schemes.
       </td>
       <td align="center">
          0..&#8734;
       </td>
       <td>
          User
       </td>
       <td>
          The format is dependent upon scheme.
       </td>
    </tr>
    <tr>
       <td></td>
       <td></td>
       <td><a name="id_2.4.1"/>2.4.1</td>
       <td nowrap="nowrap">
          <code>nameIdentifierScheme</code>
       </td>
       <td>The name of the name identifier scheme.
       </td>
       <td align="center">
          1
       </td>
       <td>
          User
       </td>
       <td>
          If nameIdentifier is used, nameIdentifierScheme is mandatory. Examples: ORCID (17), ISNI (18)
       </td>
    </tr>
    <tr>
       <td></td>
       <td></td>
       <td><a name="id_2.4.2"/>2.4.2</td>
       <td nowrap="nowrap">
          <code>schemeURI</code>
       </td>
       <td>The URI of the name identifier scheme.
       </td>
       <td align="center">
          0..1
       </td>
       <td>
          User
       </td>
       <td>
          Examples: http://www.isni.org, http://orcid.org, http://www.crossref.org/fundref/
       </td>
    </tr>
    <tr>
       <td></td>
       <td><a name="id_2.5"/>2.5</td>
       <td></td>
       <td nowrap="nowrap">
          <code>affiliation</code>
       </td>
       <td>The organisational or institutional affiliation of the contributor.
       </td>
       <td align="center">
          0..&#8734;
       </td>
       <td>
          User
       </td>
       <td>
          Free text. The creator’s nameType may be Organizational or Personal. In case of an organizational creator, e.g. a research group, you can add here the name of the formal institution to which the creator belongs. e.g. LifeWatch Eric, Datacite, ecc
       </td>
    </tr>
    <tr>
       <td></td>
       <td></td>
       <td><a name="id_2.5.1"/>2.5.1</td>
       <td nowrap="nowrap">
          <code>affiliationIdentifier</code>
       </td>
       <td>Uniquely identifies the organizational affiliation of the creator.
       </td>
       <td align="center">
          0..1
       </td>
       <td>
          User
       </td>
       <td>
          The format is dependent upon schema. Examples : https://ror.org/04aj4c181 , https://grid.ac/institutes/grid.461819.3
       </td>
    </tr>
    <tr>
       <td></td>
       <td></td>
       <td><a name="id_2.5.2"/>2.5.2</td>
       <td nowrap="nowrap">
          <code>affiliationIdentifierScheme</code>
       </td>
       <td>The name of the affiliation identifier schema.
       </td>
       <td align="center">
          1
       </td>
       <td>
          User
       </td>
       <td>
          If <code>affiliationIdentifier</code> is used, affiliationIdentifierScheme is mandatory.E.g: ROR, GRID
       </td>
    </tr>
    <tr>
       <td></td>
       <td></td>
       <td><a name="id_2.5.3"/>2.5.3</td>
       <td nowrap="nowrap">
          <code>SchemeURI</code>
       </td>
       <td>The URI of the affiliation identifier schema.
       </td>
       <td align="center">
          1
       </td>
       <td>
          User
       </td>
       <td>
          E.g: http://www.isni.org, http:/orcid.org, https://ror.org/, https://www.grid.ac/
       </td>
    </tr>
    <tr>
       <td><a name="id_3"/>3</td>
       <td></td>
       <td></td>
       <td nowrap="nowrap">
          <code>Title</code>
       </td>
       <td>A name or title by which a resource is known. May be the title of a dataset or the name of a piece of software.
       </td>
       <td align="center">
          1..&#8734;
       </td>
       <td>
          User
       </td>
       <td>
          Free text.
       </td>
    </tr>
    <tr>
       <td></td>
       <td><a name="id_3.1"/>3.1</td>
       <td></td>
       <td nowrap="nowrap">
          <code>titleType</code>
       </td>
       <td>The type of Title.
       </td>
       <td align="center">
          0..1
       </td>
       <td>
          User/System
       </td>
       <td>
          Controlled List Values: AlternativeTitle, Subtitle, TranslatedTitle, Other
       </td>
    </tr>
    <tr>
       <td><a name="id_4"/>4</td>
       <td></td>
       <td></td>
       <td nowrap="nowrap">
          <code>Publisher</code>
       </td>
       <td>The name of the entity that holds, archives, publishes prints, distributes, releases, issues, or produces the resource. This property will be used to formulate the citation, so consider the prominence of the role.
       </td>
       <td align="center">
          1
       </td>
       <td>
          User
       </td>
       <td>
          Examples: LifeWatch ERIC, World Data Center for Climate (WDCC); GeoForschungsZentrum Potsdam (GFZ); Geological Institute, University of Tokyo
       </td>
    </tr>
    <tr>
       <td><a name="id_5"/>5</td>
       <td></td>
       <td></td>
       <td nowrap="nowrap">
          <code>PublicationYear</code>
       </td>
       <td>The year when the data was or will be made publicly available. In the case of resources such as software or dynamic data where there may be multiple releases in one year, include the Date/dateType/dateInformation property and sub-properties to provide
          more information about the publication or release date details.
       </td>
       <td align="center">
          1
       </td>
       <td>
          User
       </td>
       <td>
          <code>YYYY</code> If an embargo period has been in effect, use the date when the embargo period ends.In the case of datasets, ""publish;"" is understood to mean making the data available on a specific date to the community of researchers. If there is no standard publication year value, use the date that would be preferred from a citation perspective."
       </td>
    </tr>
    <tr>
       <td><a name="id_10"/>10</td>
       <td></td>
       <td></td>
       <td nowrap="nowrap">
          <code>ResourceType</code>
       </td>
       <td>A description of the resource.
       </td>
       <td align="center">
          1
       </td>
       <td>
          User
       </td>
       <td>
          The format is open, but the preferred format is a single term of some detail so that a pair can be formed with the sub property.Text formats can be free-text OR terms from the CASRAI Publications resource type list. Examples: Dataset/Census Data, where ""Dataset"" is resourceTypeGeneral value and ""Census Data"" is ResourceType value. Text/Conference Abstract, where ""Text"" is resourceTypeGeneral value and ""Conference Abstract"" is resourceType value aligned with CASRAI Publications term. E.G.: Terminology Artifact/Thesaurus
       </td>
    </tr>
    <tr>
       <td></td>
       <td><a name="id_10.1"/>10.1</td>
       <td></td>
       <td nowrap="nowrap">
          <code>resourceTypeGeneral</code>
       </td>
       <td>The general type of a resource.
       </td>
       <td align="center">
          1
       </td>
          <td>
          User
          </td>
          <td>
          Controlled List Values: Audiovisual, Collection, Dataset, Event, Image, InteractiveResource, Model, PhysicalObject, Service, Software, Sound, Text, Workflow, Other. E.G. controlled vocabulary, Thesaurus, Ontology.
          </td>
          </tr>
  </table>
<p align="justify">In <b>EcoPortal</b> the user enters the DataCite metadata after clicking the <a href="http://ecoportal.lifewatchitaly.eu/ontologies/new" target="_blank">Submit New Ontology</a> button on the <a href="http://ecoportal.lifewatchitaly.eu/ontologies" target="_blank">Ontology Browser page</a>.
<br/>Once the information relating to the loaded semantic resource has been entered, the form <b>NEW METADATA</b> is shown where the user must fill in to add the DataCite metadata: 
</p>
<div align="justify">
<ul>
<li><a href="#id_1"><b>Identifier</b></a>, <a href="#id_1.1"><b>identifierType</b></a>: the user can select in the Type field:</li>
</ul>
<img src="https://github.com/lifewatch-eric/documentation/blob/main/assets/img/DataCiteMetadata/identifierLabel.png" alt="identifierList"/>
<ul>
<li><b>DOI</b>: if you have the DOI for that semantic resource, select DOI and enter it in the Identifier field.</li>
<li><b>Other</b>: if you have another type of identifier, select Other and enter it in the Identifier field.</li>
<li><b>None</b>: if you do not have the DOI for that semantic resource, you can select the tick(<b>I want require a DOI</b>) to request the DOI from the EcoPortal administration.</li>
</ul>
<img src="https://github.com/lifewatch-eric/documentation/blob/main/assets/img/DataCiteMetadata/identifier.png" alt="identifier"/>

<ul>
<li><a href="#id_2"><b>Creator</b></a>, <a href="#id_2.1"><b>creatorName</b></a>, <a href="#id_2.2.1"><b>nameType</b></a>, <a href="#id_2.2.2"><b>givenName</b></a>, <a href="#id_2.3"><b>familyName</b></a>, <a href="#id_2.4"><b>nameIdentifier</b></a>, <a href="#id_2.4.1"><b>nameIdentifierSchememe</b></a>, <a href="#id_2.4.2"><b>schemeURI</b></a>, <a href="#id_2.5"><b>affiliation</b></a>, <a href="#id_2.5.1"><b>affiliationIdentifier</b></a>, <a href="#id_2.5.2"><b>affiliationIdentifierSche</b></a>, <a href="#id_2.5.3"><b>SchemeURI</b></a></li>
</ul>
<img src="https://github.com/lifewatch-eric/documentation/blob/main/assets/img/DataCiteMetadata/creatorsPerson.png" alt="creatorsPerson"/>
<img src="https://github.com/lifewatch-eric/documentation/blob/main/assets/img/DataCiteMetadata/creatorsOrganization.png" alt="creatorsOrganization"/>
<ul>
<li><a href="#id_3"><b>Title</b></a>, <a href="#id_3.1"><b>titleType</b></a></li>
</ul>
<img src="https://github.com/lifewatch-eric/documentation/blob/main/assets/img/DataCiteMetadata/titles.png" alt="titles"/>
<ul>
<li><a href="#id_4"><b>Publisher</b></a>, <a href="#id_5"><b>PublicationYear</b></a>, <a href="#id_10"><b>ResourceType</b></a>, <a href="#id_10.1"><b>resourceTypeGeneral</b></a></li>
</ul>
<img src="https://github.com/lifewatch-eric/documentation/blob/main/assets/img/DataCiteMetadata/publisher-publication-resource.png" alt="publisher-publication-resource"/>
  

<a name="howtoupdate"/>

# How to update?

<a name="updateresource"/>

* ## Updating an existing Semantic Resource submission
  If your semantic resource already is in EcoPortal and you have a new version, it can be updated in one of two ways if you are logged in as a manager of the semantic resource.

  If the original submission was set to automatically update from a source URL, you can learn the source URL using the Submissions edit icon (pencil icon to the right of the Submissions header on the Summary page). EcoPortal examines the content at this URL nightly, and re-submits the content if it has changed in any way (determined by the checksum). If the updated submission does not parse, the semantic resource manager(s) should be notified via email.

  If the original submission was not set to automatically update, or if you want to update the semantic resource immediately, you can upload the semantic resource directly from your computer. This will begin the upload process immediately, and schedule the semantic resource to be parsed shortly thereafter. (After the successful submission, don't forget to re-enter the URL and setting for the automatic update process, if you want that to be enabled.) Usually semantic resource parsing is complete within a few minutes to an hour, except for large semantic resources; semantic resource indexing and automatic mappings occur overnight (Pacific Time).

  To begin this process, click on the plus sign to the right of the Submissions header on the [Summary page](http://ecoportal.lifewatchitaly.eu/ontologies/FISHTRAITS/?p=summary). This gives you a chance to update the metadata for the submission, and change the way it is uploaded to EcoPortal (manually from a local file, or automatically from a URL).

<a name="updatemetadata"/>

* ## Updating metadata for your submission

  If you just want to change the metadata for your semantic resource's latest submission, use the Submissions edit (pencil) icon to the right of the Submissions header on the [Summary page](http://ecoportal.lifewatchitaly.eu/ontologies/FISHTRAITS/?p=summary). Although the UI implies the new semantic resource will be downloaded, this should not occur if you do not change the download settings; only your metadata changes will be saved.

<a name="updatesettings"/>

* ## Updating Semantic Resource settings

  To change the settings for the semantic resource — this includes things like name, administrators, viewing restrictions, categories, and whether the semantic resource is a View of another semantic resource — **click** on the edit (pencil) icon to the far right of the semantic resource name (at the top of the page).
Note that you can not change the semantic resource acronym, because EcoPortal uses this as a primary key and identifier for the semantic resource. If you want your semantic resource to have another acronym, you would need to resubmit it as a new semantic resource, using the new **acronym**, and then ask us to delete or deprecate the previous semantic resource.



