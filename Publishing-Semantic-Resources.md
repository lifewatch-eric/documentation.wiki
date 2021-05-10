<div align="justify">

***

> - [How to publish?](#howtopublish)
>   * [Publishing a Semantic Resource](#publishresource)  
>   * [EcoPortal Metadata Schema](#ecoportalmetadata)   
> - [How to update the semantic resource?](#updateresource)  
>   * [Edit Settings](#editsettings)   
>   * [Add Submission](#addsubmission)
>   * [Edit Submission](#editsubmission)

***

<a name="howtopublish"/>

# How to publish?


<a name="publishresource"/>

* ## Publishing a Semantic Resource 

  In order to publish a semantic resource on the EcoPortal website, you first need to [Create an Account](http://ecoportal.lifewatch.eu/accounts/new). Once your account is set up, you can  [Login](http://ecoportal.lifewatch.eu/login?redirect=http%3A%2F%2Fecoportal.lifewatchitaly.eu%2F) to start the publishing process.

  From the main EcoPortal page, navigate to Tools -> [Publish](http://ecoportal.lifewatch.eu/ontologies/new). Alternatively, if you are on the Browsing page (from Tools -> [Browse](http://ecoportal.lifewatch.eu/ontologies)), you may publish your semantic resource by clicking on the "Publish New Semantic Resource" button.
 
  In the resulting form, you will be asked to fill out some metadata about your semantic resource:   

    - **Name**: name of the semantic resource
    - **Acronym**: semantic resource acronym 
    - **Administrators**: you can select the administrators of the resource. Please note that they must be registered in EcoPortal otherwise they are not shown on the users list. The administrators of the resource can edit the list and make submissions.
    - **Viewing restriction**: you can select whether the resource is to be submitted for public viewing (i.e., all users, even ones not registered on the EcoPortal, may see it on the resources list and may display its contents) or for private viewing only, indicating in the form the accounts that can access it.
    - **Categories**: you can select the categories to which the resource belongs, for example to improve the search tools.
      > For the moment, this functionality is not active. It will be activated in the near future, with the incorporation of categories from a published thesaurus.
    - **View**: you can check "this semantic resource is a view of" if you want to create a new semantic resource as a [view](https://github.com/lifewatch-eric/documentation/wiki/EcoTools#viewsarea) of a selected semantic resource from the dropdown field.

    You can also check the "Subscribe to email notifications for new notes" box if you are interested in receiving notifications when users of the EcoPortal community post notes on your published resource.

    ![Publish New Semantci Resource Page](https://github.com/lifewatch-eric/documentation/blob/main/assets/img/EcoTools/publishNewSemanticResource.png)

    Once you have filled out the form, click the "Create semantic resource" button in order to create the summary page for your semantic resource. Finally, on the summary page, clicking on the "Add submission” link you can fill in the new submission form where you will be able to specify:  
    - **Format**: here you can specify whether you have used the Unified Medical Language System (`UMLS`), the Open Biological and Biomedical Ontology (`OBO`), or the Simple Knowledge Organisation System (`SKOS`) to create your semantic resource. Alternatively, if you’re uploading an `OWL` ontology, you may choose OWL from the dropdown menu; in this case, and if your annotation properties have meaningful names (e.g., `dc:description`), please refrain from changing the specified default properties (`Preferred Name Property`, `Synonym Property`, `Definition Property`, and `Author Property`); map the default properties to your annotation properties only if the latter have coded names (e.g., `BFO_0000179`).
    - **Status**: submission release status (Alpha, Beta, Production, Retired);
    - **Release Date**: date of issue of the submission;
    - **Location**: you can choose whether to upload only metadata for your resource or metadata, class/concept and properties. For this latter choice, you can upload the resource using the URL or selecting a file on your local file system; 
    - **Home Page**: URL of the home page of the resource if it exists;
    - **Documentation Page**: URL of the resource documentation if it exists;
    - **Publications Page**: URL of articles or other products (e.g. book, book chapter, report) in which the semantic resource is referenced (e.g. DOI of a scientific article).

    ![Add new Submission Page](https://github.com/lifewatch-eric/documentation/blob/main/assets/img/EcoTools/addNewSubmission.png)

    Once you have created the semantic resource submission, usually right away you can access its basic information and possibly its classes, if there are not too many of them. More detailed indexing takes place asynchronously, often scheduled at night. All of that should be finished by the next day (Pacific Time); if not, please send an email to the support list. 

    Once the semantic resource has been indexed, you can fill in the submission information by specifying the EcoPortal metadata.

<a name="ecoportalmetadata"/>

* ## EcoPortal Metadata
  EcoPortal Metadata Schema are based on the [metadata schema provided by BioPortal](https://www.bioontology.org/wiki/BioPortal_Metadata), and extended with some metadata fields from [DataCite Metadata Schema v4.3](https://schema.datacite.org/). In particular, for this latter, we integrated only the metadata needed to obtain the [DOI (Digital Object Identifier)](https://www.doi.org/), which are: `identifier`, `creator`, `title`, `publisher`, `publication year` and `resource type`.
  In the table reported below you can see all the metadata fields used in EcoPortal.
  <table>
    <tr>
       <th colspan="3" scope="colgroup">ID</th>
       <th>Field</th>
       <th>Description</th>
       <th>Cardinality</th>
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
          The main researchers / institution / organization involved in producing the resource, in priority order.
       </td>
       <td align="center">
          1..&#8734;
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
    </tr>
    <tr>
       <td></td>
       <td></td>
       <td><a name="id_2.1.1"/>2.1.1</td>
       <td nowrap="nowrap">
          <code>nameType</code>
       </td>
       <td>
           The type of the name
       </td>
       <td align="center">
          0..1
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
          </tr>
   </table>

   **Note**: The fourth column, Cardinality, indicates cardinality/quantity constraints for the properties as follows: 
     - 0-&#8734; = optional and repeatable
     - 0-1 = optional, but not repeatable
     - 1-&#8734; = required and repeatable
     - 1 = required, but not repeatable

   In this metadata form, you can also ask for a DOI for the semantic resource that you are publishing. 
As you can see in the picture below, there are different options:
     - if you do not have the DOI for that semantic resource, you can request it by selecting “None” in the Type field and selecting the checkbox “I want to request a DOI”;
     - if you already have the DOI for that semantic resource, select “DOI” in the Type field and enter the DOI in the Identifier field;
     - if you have another type of identifier, select “Other” in the Type field and enter the ID in the Identifier field. 

    ![Identifier](https://github.com/lifewatch-eric/documentation/blob/main/assets/img/DataCiteMetadata/identifierLabel.png)


<a name="updateresource"/>

# How to update the semantic resource?
If you are logged in as a manager of the semantic resource and you access the summary page in the menu area, the following sections will appear:
  - Edit settings
  - Add submission
  - Edit submission

<a name="editsettings"/>

* ## Edit Settings
  This section allows you to change the settings for the semantic resource (e.g., name, administrators, viewing restrictions, categories, etc.). Note that you cannot change the semantic resource acronym, because EcoPortal uses this as a primary key and identifier. If you want to have another acronym, you have to submit a new semantic resource, using the new acronym, and then ask us to delete or deprecate the previous semantic resource.

<a name="addsubmission"/>

* ## Add Submission
  This section allows you to update the previously submitted semantic resource with a new version and to update the metadata for the submission. You can update the semantic resource in one of the following two ways:
    - if the original submission was set to automatically update from a source URL, EcoPortal examines the content at this URL nightly, and re-submits the content if it has changed in any way (determined by the checksum). If the updated submission does not parse, the semantic resource manager(s) will be notified via email;
    - if the original submission was not set to be automatically updated, or if you want to immediately update the semantic resource, you can upload the semantic resource directly by selecting a file from your computer. This will begin the upload process, and schedule the semantic resource to be parsed shortly thereafter. (After successful submission, don't forget to re-enter the URL and settings for the automatic update process, if you want that to be enabled.) Usually, semantic resource parsing is completed quickly, from a few minutes to an hour, except for large semantic resources; semantic resource indexing and automatic mappings occur overnight (Pacific Time).

<a name="editsubmission"/>

* ## Edit Submission
  This section allows you to update the metadata for the latest submission of your semantic resource, by editing the information on the metadata form. Moreover, you can also replace the URL or the local file if you made a mistake when you have submitted. Once you have edited the form, click on the "Save Submission" button. If you do not change the "Location" settings of the resource, only the changes to the metadata will be saved.


</div>

