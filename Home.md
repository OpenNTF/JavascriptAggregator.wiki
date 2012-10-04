The purpose of this wiki is to provide useful information about the Javascript Aggregator (JAGGR) project.  JAGGR is an OSGi servlet that provides aggregation and code minification services to an AMD loader that supports the loader extension API.  At the time of this writing, the Dojo loader in Dojo 1.7.3 and 1.8 supports this API.

## What is AMD?
AMD stands for Asynchronous Module Definition.  The [AMD API](https://github.com/amdjs/amdjs-api/wiki/AMD) specifies a mechanism for defining modules such that the module and its dependencies can be asynchronously loaded.  Organizing JavaScript code into modules aids development by promoting modularization and code reuse, but can result in an excessive number of requests, impacting the performance of web applications. 

There are two general approaches to resolving this problem:
* Static layer builds - collections of minified and aggregated modules organized into pre-defined layers that are defined by developers
* On-demand module aggregation and minification performed by some server-side process

## JAGGR Features

JAGGR is an instance of the later approach.  It utilizes a client-side component that hooks into extensions provided by an AMD loader in order to collect and combine requests for multiple modules into a single HTTP request/response.  In addition to module aggregation, the JAGGR also provides:

* [JavaScript minification](https://github.com/OpenNTF/JavascriptAggregator/wiki/JavaScript-minification) using the Google Closure compiler
* [Code trimming using has.js feature detection](https://github.com/OpenNTF/JavascriptAggregator/wiki/Code-trimming-using-has.js-feature-detection)
* [Require list expansion](https://github.com/OpenNTF/JavascriptAggregator/wiki/Require-list-expansion) to reduce the cascade of requests resulting from dependency discovery as modules are loaded on the client
* [CSS Optimizations](https://github.com/OpenNTF/JavascriptAggregator/wiki/CSS-optimizations)
* [i18n resource consolidation](https://github.com/OpenNTF/JavascriptAggregator/wiki/i18n-resource-consolidation)
* [Caching](https://github.com/OpenNTF/JavascriptAggregator/wiki/Caching) of previously built/minified output for quicker response on subsequent requests

##Extensibility

JAGGR supports extensibility through the eclipse extension registry which is supported by the OSGi framework.  Three extension points are provided.  They are:

* com.ibm.servlets.amd.aggregator.resourcefactory - Provides the ability for third-parties to support resources in alternate repositories such as jar files, databases, etc.  By default, JAGGR supports resources on the server's file system and in OSGi bundles.
* com.ibm.serlvets.amd.aggregator.modulebuilderfactory - Provides the ability for third-parties to support build/minification of resource types specified by file extension (e.g. css, html, etc.).  JAGGR provides default implementations for the javascript and css builders.
* com.ibm.servlets.amd.aggregator.httptransport - Enables third parties to provide named HTTP transport implementations.  The HTTP transport is the component responsible for extending the client loader, forming the HTTP requests to the server and on the server, for parsing and interpreting the request

## Transparency

A major design goal for JAGGR is that it's use is transparent to the application.  This means that JAGGR does not impose any coding requirements or provide any API for use by the client application (other than requiring a loader config property).  If your application is written to use an AMD loader, and that loader supports the loader extension API, then you may start using JAGGR by providing a bit of config information and loading the script that contains the loader extension code.  And you can easily switch between using, or not using, JAGGR simply by choosing whether or not to load the loader extension code.
