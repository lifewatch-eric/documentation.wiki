***

> [Programming with the EcoPortal API](#ecoportalapi)  
>   - [Getting an API key](#apikey)  
>   - [NCBO Widgets](#ncbowidgets)  
>     * [Types of NCBO Widgets and use cases](#typesncbowidgets)  
>     * [How to use NCBO Widgets](#howtousencbowidgets)  
>       * [Term-selection field on a form](#termselectionfield)  
>         * [Hidden form elements auto-generated](#hiddenformelements)  
>         * [Optional attributes](#optionalattributes)  
>       * [Semantic resource search widget](#semanticresourcesearchwidget)  
>       * [Semantic resource visualization widget](#semanticresourcevisualizationwidget) 
>       * [NCBO Semantic resource Tree Widget](#ncbosemanticresourcetreewidget) 
>         * [Description](#description)
>         * [Location](#location)   
>         * [Setup](#setup)
>         * [Callbacks and Event Triggers](#callbacksandeventtriggers)   
>         * [Public Methods](#publicmethods)

***

<a name="ecoportalapi"/>

# Programming with the EcoPortal API
Documentation about how to use the EcoPortal REST API to access information is available here:
 - http://ecoportal.lifewatch.eu:8080/documentation   

   <a name="apikey"/>

   * ## Getting an API key
     Use of the EcoPortal REST API requires an API key. To retrieve your API key, [log into your account](http://ecoportal.lifewatchitaly.eu/account) on the EcoPortal website. Your API key will be listed in plain text on your account page. E.g.

     ![api key image](https://github.com/lifewatch-eric/documentation/blob/main/assets/img/UISemanticResources/apikey.png)

     If you don't have an account, you'll need to [create one](./ecotools#registrationecoportal).

   <a name="ncbowidgets"/>

   * ## NCBO Widgets
     NCBO widgets are the HTML or Javascript code that you can put on your Web site or Web form to use EcoPortal functionality there. Using NCBO Widgets is just one of the ways in which you can use the NCBO technology directly on your Web site or in your application.
