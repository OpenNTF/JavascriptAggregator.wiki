 The loader extension config is specified on the client using the combo property of the require AMD loader config as illustrated in the following example.
<pre>
require = {
    paths: {
        // define module paths
    },
    packages: {
        // define module packages
    },
    <strong>combo: {
        contextPath: "testaggr",
        expandRequire: true,
        extraArgs: {
            foo: "bar"
        }
    }</strong>
};
</pre>
The AMD loader config, along with the loader extension config (the combo property), must be specified before the Aggregator provided loader extension JavaScript and the AMD loader are loaded.  A number of config properties are honored only when the Aggregator is running in development mode.  These are identified in the table below.  See [Options](Options) for information on how to run the Aggregator in development mode.   The loader extension config may specify the following properties:
<table align="left" border="1" cellpadding="1" cellspacing="1" style="width: 99%;">
	<thead>
		<tr>
			<th scope="col" style="width: 100px;">
				Property</th>
			<th scope="col">
				Description</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>
				<strong>contextPath</strong></td>
			<td>
				The URL path of the Aggregator service.&nbsp; This is typically the value of the alias attribute in the &lt;servelt&gt; element defining the <a href="Asynchronous%20Module%20Definition%20%28AMD%29%20Aggregation%20Servlet/page/The%20Aggregator%20servlet">Aggregator servlet</a> in plugin.xml, but it may also be a page relative URL&nbsp; This property is required.</td>
		</tr>
		<tr>
			<td>
				<strong>expandRequire</strong></td>
			<td>
				If boolean true or <span style="font-family:courier new,courier,monospace;">"true"</span> or <span style="font-family:courier new,courier,monospace;">"1"</span>, then the Aggregator will perform <a href="/wikis/home/wiki/Asynchronous%20Module%20Definition%20%28AMD%29%20Aggregation%20Servlet/page/Require%20list%20expansion" lconnwikimacro="wikilink" lconnwikiparamwikipage="Require list expansion">require list expansion</a>.&nbsp; If the value of this property is the string <span style="font-family:courier new,courier,monospace;">"log"</span>, then the Aggregator will perform require list expansion with logging to the browser console (using console.log()) of detailed information about the expansion.&nbsp; This information is useful in analyzing why a particular module is included, or not included, in an expanded require list.&nbsp; This property maps directly to the <strong>expandRequire </strong>URL query arg for the Aggregator servlet.&nbsp; If development mode or debug mode is not enabled, then specifying <span style="font-family:courier new,courier,monospace;">"log"</span> has the same effect as specifying <span style="font-family:courier new,courier,monospace;">"true"</span>.</td>
		</tr>
		<tr>
			<td>
				<strong>optimize</strong></td>
			<td>
				<p>
					One of <span style="font-family:courier new,courier,monospace;">"simple"</span>, <span style="font-family:courier new,courier,monospace;">"whitespace"</span> or <span style="font-family:courier new,courier,monospace;">"none"</span>.&nbsp; Specifies the level of optimization performed on the requested modules.&nbsp; The default value is <span style="font-family:courier new,courier,monospace;">"simple". </span>This property maps directly to the <strong>optimize</strong> URL query arg for the Aggregator servlet.&nbsp;</p>
				<p>
					Setting the value of this property to <span style="font-family:courier new,courier,monospace;">"none" <span style="font-family:arial,helvetica,sans-serif;">has the side-effect of </span></span>disabling module name exporting (see the <strong>exportNames </strong>property in this table) because the module name exporting of JavaScript modules is performed by a custom compiler pass module using the Google closure compiler and when optimization is disabled, then the compiler is not used.</p>
				<p>
					Development mode or debug mode must be enabled for this option to be recognized.</p>
			</td>
		</tr>
		<tr>
			<td>
				<strong>cacheBust</strong></td>
			<td>
				An arbitrary string specified by the application that will be included as the value of the 'cb' query argument in all Aggregator requests.&nbsp; This property maps directly to the <strong>cb</strong> URL query arg for the Aggregator servlet.</td>
		</tr>
		<tr>
			<td>
				<strong>exportNames</strong></td>
			<td>
				<p>
					If boolean true or <span style="font-family:courier new,courier,monospace;">"true"</span> or <span style="font-family:courier new,courier,monospace;">"1"</span>, then the Aggregator will export module names in the define() functions of anonymous modules.&nbsp; In general, AMD modules should be anonymous to make them portable, but some loaders may require that module names be provided in Aggregated builds, and module names must be provided for modules that are loaded using the same request that loads the loader.&nbsp;</p>
				<p>
					Anonymous modules do not declare the module name in the define() function.&nbsp; For example, the following defines an anonymous module:</p>
<pre>
define(["dojo/connect", "dojo/query"], function(connect, query) {
    . . .
});
</pre>
				<p>
					When a module is requested and this option is specified, the name used to request the module is inserted into the define function as the first parameter, so if the module containing the example above is requested as js/moduleA, then the define function will be rewritten by the Aggregator as follows:</p>
<pre>
define("js/moduleA", ["dojo/connect", "dojo/query"], function(connect, query) {
    . . .
});
</pre>
				
					This option does not work when optimze='none' is specified because the functionality is implemented by a custom compiler pass and the compiler is not used when optimization is disabled.
				<p>
					This option maps directly to the <strong>exportName</strong> URL query arg for the Aggregator servlet.</p>
			</td>
		</tr>
		<tr>
			<td>
				<strong>extraArgs</strong></td>
			<td>
				Aggregator extensions may support additional query args in Aggregator URLs.&nbsp; This property provides a mechanism for applications to specify name/value pairs for arbitrary query args. The value is an object who's property names and values are mapped directly to URL query arg names and values for all Aggregator requests.</td>
		</tr>
		<tr>
			<td>
				<strong>featureFilter</strong></td>
			<td>
				Optionally specifies a JavaScript function that accepts feature name and returns true if the feature name and value should be sent to the server or false if it should be filtered out.</td>
		</tr>
		<tr>
			<td>
				<strong>showFilenames</strong></td>
			<td>
				<p>
					If boolean true or <span style="font-family:courier new,courier,monospace;">"true"</span> or <span style="font-family:courier new,courier,monospace;">"1"</span>, then a line-feed plus a javascript comment string containing the name and location of the resource on the server will be included before the contents of each aggregated module in the response.&nbsp; The default value is false.&nbsp; This option maps directly to the <strong>showFilenames</strong> URL query arg for the Aggregator servlet.&nbsp;</p>
				<p>
					Development mode or debug mode must be enabled for this option to be recognized.</p>
			</td>
		</tr>
		<tr>
			<td>
				<strong>noCache</strong></td>
			<td>
				<p>
					If boolean true or "true" or "1", then the aggregator will ignore cache files on the server and always build the response from scratch, and Aggregator responses will contain the "Cache-Control:no-store" header to prevent the response from being cached by the browser or third-party caches.&nbsp; Useful when developing/debugging module builders or trying to verify that an issue is not cache related.&nbsp; This option malps directly to the <strong>noCache</strong> URL query arg for the Aggregator servlet.&nbsp; This option has no effect if development or debug mode is not enabled.</p>
				<p>
					Note: this options does not bypass the use of the cached dependency map used in require list expansion.</p>
			</td>
		</tr>
	</tbody>
</table>