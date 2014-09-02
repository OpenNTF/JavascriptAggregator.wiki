### My app works without the aggregator but fails when using it.  How can I debug the problem?
The aggregator supports various [query args](../wiki/Servlet-query-args) that invoke debugging features.  These query args are supported when debug or development mode are enabled. To use the query args, you need to be able to propagate query args specified in the URL for your application to the aggregator loader extension config.  See the sample application's [test.html](../blob/master/jaggr-sample/WebContent/test.html) and [loaderConfig.js](../blob/master/jaggr-sample/WebContent/js/loaderConfig.js) to see how this may be done.
The following query args can be used to help debug your application:
<dl>
<dt>optimize</dt>
<dd>Value can be <code>simple</code> (default), <code>whitespace</code>, or <code>none</code>.  Controls the level of optimization/minification performed on JavaScript and CSS files.</dd>
<dt>showFilenames</dt>
<dd>If <code>true</code, then each module in an aggregated response will be preceded by a comment identifying the name and location of the source file that provided the content.<dd>
<dt>noCache</dt>
<dd>If <code>true</code>, then the aggregator will ignore any cached data and build the response from scratch.  It will also include the Cache-Contrl:no-store header in all aggregator responses.</dd>
<dt>expandRequire</dt>
<dd>If value = <code>log</code>, then diagnostic information related to require list expansion will be written to the browser's JavaScript console</dd>
<dt>hasBranching</dt>
<dd>If <code>false</code>(default = <code>true</code>), then <a href="../wiki/Require-list-expansion#has-plugin-branching-in-require-list-expansion">has! plugin branching</a> will not be performed.</dd>
</dl>
The debugging query args are disabled by default, but can be enabled by specifying one of the following console commands:
```
aggregator setoption <servlet-name> developmentMode true
```
or 
```
aggregator setoption <servlet-name> debugMode true
```
Alternatively, if you don't have access to an OSGi console, you can add ```developmentMode=true``` or ```debugMode=true``` to aggregator properties file.  See [Options](../wiki/Options) for more details, and for descriptions of the features enabled by debug and development modes.

**Note**: depending on the console command processor installed in your OSGi framework, the command separator can be either a space or a colon.  To see which separator you need to use, try entering the commands ```aggregator help``` and ```aggregator:help```.  The examples in this page all use the space separator, but if your command processor uses the colon, then you should adapt the examples accordingly.

You can also try enabling loader debugging by setting the ```dojo-error-api``` and ```dojo-trace-api``` features, as well as specifying loader trace logging options (see the ```trace``` property in [loaderConfig.js](../blob/master/jaggr-sample/WebContent/js/loaderConfig.js).
