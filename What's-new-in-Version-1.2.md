* The code has been refactored to separate out OSGi dependencies from core functionality.  This is intended to make it easier to leverage JAGGR functionality in non-OSGi environments.  We expect to provide a non-OSGi sample application, packaged as a WAR application, in a future release.

  Core JAGGR functionality can now be found in the jaggr-core project, while OSGi specific functionality can be found in the jaggr-service project.

* Add module builder for [LESS](http://lesscss.org/features/#features-overview-feature) stylesheets.

* The `exportNames` loader extension config param and URL query arg have been removed.  Module names are now always exported.

* Use of [`optimize=none`](The-loader-extension-config#optimize) loader extension config property no longer disables some JAGGR features such as require list expansion and module name exporting.

* Remove overloading of [`modules`](Servlet-query-args#modules) query arg.  The [`modules`](Servlet-query-args#modules) query arg is now used only for loader generated URLs.  Application generated URLs now use the [`scripts`](Servlet-query-args#scripts), [`deps`](Servlet-query-args#deps) and [`preloads`](Servlet-query-args#preloads) query args.

* Reduce the occurrence of request splitting by using advanced encoding techniques to specify module names and features states in request URLs.  

* Provide [request decoder](../wiki/Decoding-Aggregator-request-URLs) module for client-side diagnostic purposes.

* Enhance extensibility by adding [com.ibm.jaggr.service.serviceprovider](../wiki/Extensibility#comibmjaggrserviceserviceprovider) extension point for third-party extensions that wish to register OSGi services used by JAGGR

* Add the [com.ibm.jaggr.core.config.IConfigScopeModifier]() service provider interface to allow third-party developers to extend the config scope used to evaluate the [Server-side AMD config](../wiki/The-Server-side-AMD-Config-file). This enables the addition of functions and properties that can be referenced by the config JavaScript.

* Add the [getBundleVersionsHash()](The-Server-side-AMD-Config-file#user-content-getbundleversionhash) config scope function which returns an MD5 hash of bundle header values for the specified bundles.  This function may be used by the [Server-side AMD config](../wiki/The-Server-side-AMD-Config-file) JavaScript to assign a value to the [`cacheBust`](The-Server-side-AMD-Config-file#cachebust) config property which will be updated whenever the bundle header values in any of the specified bundles changes.  The function also serves as an example on how to use the [com.ibm.jaggr.service.serviceprovider](../wiki/Extensibility#comibmjaggrserviceserviceprovider) extension point and the [com.ibm.jaggr.core.config.IConfigScopeModifier]() service provider interface to extend the config scope.

* The <a href="../wiki/CSS-optimizations#user-content-inlineableimagetypes">inlineableImageTypes</a> config property can now be specified as a property map of file-extension/mime-type pairs, so that mime types which are not known by the JVM can be supported.  The original value type of a comma delimited list of mime types is still supported.

* Performance improvements (especially for dependency scanning) through the use of the nio (Native I/O) package on Java 7 platforms.

* Fix alias resolution to more closely resemble the behavior of the Dojo loader.

* Variable substitution of the form <code>${<i>varname</i>}</code> using Java system properties and/or services that implement the [com.ibm.jaggr.core.IVariableResolver](http://openntf.github.io/JavascriptAggregator/jaggr-core/apidocs/com/ibm/jaggr/core/IVariableResolver.html) interface are now supported for all servlet and extension init params.

* Add the <strong>alias</strong> and <strong>resource-id</strong> init params which allow defining of paths to aggregated and non-aggregated resources within the aggregator servlet's URL namespace.  See [Servlet init-params](../wiki/Servlet-init-params) for details.

* Add the [getProperty](../wiki/The-Server-side-AMD-Config-file#user-content-getproperty) function  to the server-side AMD Config JavaScript scope.  This function can be invoked by the config JavaScript to get the values of properties provided by Java system properties and/or services that implement the [com.ibm.jaggr.core.IVariableResolver](http://openntf.github.io/JavascriptAggregator/jaggr-core/apidocs/com/ibm/jaggr/core/IVariableResolver.html)

* Various bug fixes.
