 The Aggregator may be extended by third-parties to provide additional functionality not available with the base implementation.  Extensions are implemented though the Eclipse extension registry by OSGi bundles providing extensions for the following Aggregator extension points:

## Aggregator Extension-points
### <u>com.ibm.jaggr.service.modulebuilder</u>
This extension point allows third-parties to provide support for additional module builders.  The Aggregator provides module builders for JavaScript files, i18n JavaScript resource files, CSS files, LESS files, and text resources.   The following markup declaring the default modulebuilder extensions is from the Aggregator's plugin.xml:   
<pre>
    &lt;extension
           id="default.modulebuilders"
           point="com.ibm.jaggr.service.modulebuilder"&gt;
           &lt;builder extension="js"
               class="com.ibm.jaggr.service.impl.modulebuilder.javascript.I18nModuleBuilder"/&gt;
           &lt;builder extension="js"
               class="com.ibm.jaggr.service.impl.modulebuilder.javascript.JavaScriptModuleBuilder"/&gt;
           &lt;builder extension="less"
               class="com.ibm.jaggr.core.impl.modulebuilder.less.LessModuleBuilder"/&gt;
           &lt;builder extension="css"
               class="com.ibm.jaggr.service.impl.modulebuilder.less.LessModuleBuilder"/&gt;
           &lt;builder extension="*"
               class="com.ibm.jaggr.service.impl.modulebuilder.text.TextModuleBuilder"/&gt;
   &lt;/extension&gt;
</pre>
The module type is determined by the file type of the module resource (e.g. css, js, html, etc.).  The default module type of '*' is recognized as matching any module type that does not match another registered extension.  If the same file type is specified more than once, then the module builders associated with the file type are invoked in the order that they are specified, and the first builder to indicate that it handles the module is used to build the module.

Applications specify the id(s) of module builder extension(s) used by the application using one or more [`modulebuilders`](Servlet-init-params#modulebuilders) servlet init-params.  If no [`modulebuilders`](Servlet-init-params#modulebuilders) servlet init-param is specified, then the `default.modulebuilders` extension defined in the aggregator's [plugin.xml](../blob/master/jaggr-service/plugin.xml) is used.

Module builder extensions are required to provide an implementation of [com.ibm.jaggr.service.modulebuilder.IModuleBuilder](http://openntf.github.io/JavascriptAggregator/jaggr-service/apidocs/index.html?com/ibm/jaggr/service/modulebuilder/IModuleBuilder.html)

### <u>com.ibm.jaggr.service.resourcefactory</u>

This extension point allows third-parties to provide support for additional resource respository types as identified by the protocol, or scheme, portion of resource URIs.  The Aggregator provides support for resources residing on the server's file system and in OSGi bundles.  Extensions could provide additional support for resources residing in zip files or in databases.  The following markup declaring the default resourcefactory extensions is from the Aggregator's plugin.xml:
<pre>
   &lt;extension
   		id="default.resourcefactories" 
   		point="com.ibm.jaggr.service.resourcefactory"&gt;
   		&lt;factory scheme="file"
   			class="com.ibm.jaggr.service.impl.resource.FileResourceFactory"/&gt;
   		&lt;factory scheme="bundleentry" 
   			class="com.ibm.jaggr.service.impl.resource.BundleResourceFactory"/>&gt;
   		&lt;factory scheme="bundleresource"
   			class="com.ibm.jaggr.service.impl.resource.BundleResourceFactory"/>&gt;
   		&lt;factory scheme="namedbundleresource"
   			class="com.ibm.jaggr.service.impl.resource.BundleResourceFactory"/&gt;
   &lt;/extension&gt;
</pre>
Applications specify the id(s) of resourcefactory extension(s) used by the application using one or more **resourcefactories** [servlet init-params](../wiki/Servlet-init-params).  If no **resourcefactories** servlet init-param is specified, then the **default.resourcefactories** extension defined in the aggregator's plugin.xml is used.

Resource factory extension are required to provide an implementation of [com.ibm.jaggr.service.resource.IResourceFactory](http://openntf.github.io/JavascriptAggregator/jaggr-service/apidocs/index.html?com/ibm/jaggr/service/resource/IResourceFactory.html).

### <u>com.ibm.jaggr.service.serviceprovider</u>

This extension point allows third-parties to register OSGi service providers.  The service provider is registered with the OSGi service registry under the interface name specified by the extension's <strong>service</strong> attribute.  The following markup declaring the configextenson.bundleVersionHash service provider is from the Aggregator's plugin.xml:
<pre>
	&lt;extension
	        id="configextension.bundleVersionsHash"
	        point="com.ibm.jaggr.service.serviceprovider"&gt;
		&lt;serviceprovider 
		         class="com.ibm.jaggr.service.impl.config.BundleVersionsHash" 
		         service="com.ibm.jaggr.core.config.IConfigScopeModifier"&gt;
			&lt;init-param name="propName" value="getBundleVersionsHash"/&gt;
		&lt;/serviceprovider&gt;
	&lt;/extension&gt;
</pre>
Applications specify the id(s) of the serviceprovider extension{s) used by the application using the **serviceproviders** [servlet init-param](../wiki/Servlet-init-params).

For the **serviceprovider** element, any name/value pairs specified using the **init-param** attribute are copied to the service registration properties for the service (except for the **name** service registration property, which is always the name of the aggregator instance that is registering the service).

### <u>com.ibm.jaggr.service.httptransport</u>

This extension point allows third-parties to provide support for additional HTTP Transports.  The HTTP Transport is the Aggregator component that interfaces with the client-side AMD loader.  It provides the implementation for the client-side AMD loader extension, which is responsible for composing the HTTP requests that the loader sends to the Aggregator, and it is responsible for parsing and iterpreting the request on the server, converting URL request parameters into interface defined request attributes.

The following markup declaring the default HTTP transport is from the Aggregator's plugin.xml:
<pre>
   &lt;extension
   		id="dojo.httptransport"
   		point="com.ibm.jaggr.service.httptransport"&gt;
   		&lt;transport path="combo"
   		    class="com.ibm.jaggr.service.impl.transport.DojoHttpTransport"/&gt;
   &lt;/extension&gt;
</pre>
Applications specify the id of the transport extension used by the application using the **httptransport** [servlet init-param](../wiki/Servlet-init-params).  If no **httptransport** servlet init-param is specified, then the **dojo.httptransport** extension defined in the aggregator's plugin.xml is used.

Transport extensions are required to provide an implementation of [com.ibm.jaggr.service.transport.IHttpTransport](http://openntf.github.io/JavascriptAggregator/jaggr-service/apidocs/index.html?com/ibm/jaggr/service/transport/IHttpTransport.html).

For any extensions that accept initialization parameters specified using the init-params element, substitution variables of the form ${varname} may be used in the init-param value attribute.  The substitution variables will be resolved using Java system properties, and/or any services implementing the [com.ibm.jaggr.service.IVariableResolver](http://openntf.github.io/JavascriptAggregator/jaggr-service/apidocs/index.html?com/ibm/jaggr/service/IVariableResolver.html) interface that have been registered for the Aggregator.  If the named property cannot be resolved, then the value string is not modified.
