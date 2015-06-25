This list includes significant changes since 1.2.

* A new extension point, [com.ibm.jaggr.service.resourceconverter](Extensibility#comibmjaggrserviceresourceconvter), provides support for converting resources from one type of source content to another.  An example [JSX resource converter](The-JSX-resource-converter) is provided.

 In order to facilitate support for resource converters, some interfaces have changed.  These changes don't affect typical consumers of the Aggregator, but if you customized the Aggregator by implementing extension that use the changed interfaces, then your extensions will need to be re-compiled and may require code changes. The interfaces that have changed are:
 
 * [`com.ibm.jaggr.core.resource.IResource`](http://openntf.github.io/JavascriptAggregator/jaggr-core/apidocs/index.html?com/ibm/jaggr/core/resource/IResourceFactory.html)
 * [`com.ibm.jaggr.core.resource.IResourceVisitor`](http://openntf.github.io/JavascriptAggregator/jaggr-core/apidocs/index.html?com/ibm/jaggr/core/resource/IResourceVisitor.html)
 * [`com.ibm.jaggr.core.cache.ICache`](http://openntf.github.io/JavascriptAggregator/jaggr-core/apidocs/index.html?com/ibm/jaggr/core/cache/ICache.html)
 * [`com.ibm.jaggr.core.cache.IGenericCache`](http://openntf.github.io/JavascriptAggregator/jaggr-core/apidocs/index.html?com/ibm/jaggr/core/cache/IGenericCache.html)

* Added the [`postcss`](CSS-optimizations#postcss) config property to support server-side processing of CSS modules using [PostCSS](https://github.com/postcss) plugins.

* Added the [`serverExpandLayers`](The-Server-side-AMD-config-file#serverexpandlayers) config property to support [server-side layer expansion](Server-side-layer-expansion) as an alternative form of dependency expansion to [require list expansion](Require-list-expansion).