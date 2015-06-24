This section describes the URL query args that are honored by the Aggregator servlet, version 1.2 and greater. For pre-1.2 versions, see <a href="../wiki/Servlet-Query-Args-(Pre-1.2)">Servlet Query Args (Pre-1.2)</a>. 

In general, the core Aggregator does not know anything about URL query args.  The Aggregator relies on extensions implementing the [com.ibm.jaggr.service.httptransport](Extensibility#comibmjaggrservicehttptransport) extension point to translate URL query args into request attributes defined by the [com.ibm.jaggr.core.transport.IHttpTransport](http://openntf.github.io/JavascriptAggregator/jaggr-core/apidocs/com/ibm/jaggr/core/transport/IHttpTransport.html) interface.  In addition, module builders (extensions implementing the [com.ibm.jaggr.service.modulebuilder](Extensibility#comibmjaggrservicemodulebuilder) extension point) may support additional query args.  The table below indicates which extension implements support for which query args.

Some query args are used only in application generated requests to load a boot layer while others are used only in loader generated requests to load additional modules.  The comments in the table below indicate which apply.  Loader generated requests employ various types of data encoding to conserve space, making it difficult or impossible for a human observer to decipher the request.  A [request decoder](../wiki/Decoding-Aggregator-request-URLs) module is provided to allow for the decoding of loader generated requests on the client for diagnostic or debugging purposes.

Some query args have short-name aliases that are used by the transport when it generates a request in order to conserve URL space.  If a query arg has a short-name alias, it is listed below the long name version in the first column.
	<table border="1" cellpadding="1" cellspacing="1" style="width: 99%;">
		<thead>
			<tr>
				<th scope="col">
					Arg name</th>
				<th scope="col">
					Description</th>
				<th scope="col">
					implementing extension id</th>
			</tr>
		</thead>
		<tbody>
			<tr>
				<td>
					<strong>modules</strong> and <strong>moduleIds</strong></td>
				<td><a name="modules">
					Together, these specify encodings of the modules being requested.  Used only for loader generated requests.</td>
				<td>
					dojo.httptransport</td>
			</tr>
			<tr>
				<td>
					<strong>count</strong></td>
				<td>
					Specifies the number of modules requested by the <a href="#user-content-modules"><code>modules</code></a> and <a href="#user-content-modules"><code>moduleIds</code></a> query args.  Used only for loader generated requets.</td>
				<td>
					dojo.httptransport</td>
			</tr>
			<tr>
				<td>
					<strong>scripts</strong></td>
				<td><a name="scripts"></a>
					Specifies a comma separated list of non-AMD script modules to include in the response.  Typically used by application generated requests to load the loader config, the loader extension config, and the AMD loader, plus any other non-AMD script files that should be included in the application boot layer.</td>
				<td>
					dojo.httptransport</td>
			</tr>
			<tr>
				<td>
					<strong>deps</strong></td>
				<td><a name="deps"></a>
					Specifies a comma separated list of AMD modules to include in the response.  Used by application generated requests to specify the modules to include in the boot layer for the application.  The specified modules, along with the expanded dependencies of the specified modules will be added to the boot layer, and a synthetic require call will be invoked to initialize the modules.</td>
				<td>
					dojo.httptransport</td>
			</tr>
			<tr>
				<td>
					<strong>preloads</strong></td>
				<td>
				<a name="preloads"></a>
					Like <a href="#user-content-deps"><code>deps</code></a>, but these modules, along with their expanded dependencies, will not be initialized using a synthetic require call unless they are also direct or indirect dependencies of the modules specified in <a href="#user-content-deps"><code>deps</code></a>.  Instead, they will reside in the loader's cache, uninitialized, until required ether explicitly, or implicitly by being a dependency of a module that has been required.  This query arg is used only in application generated requests</td>
				<td>
					dojo.httptransport</td>
			</tr>			<tr>
				<td>
					<strong>has</strong></td>
				<td><a name="has"></a>
					Specifies the comma delimited list of feature names.  If the feature is true on the client, then the feature name is specified unadorned.&nbsp; If the feature is false on the client, then the feature name is preceded by a "!" character.  Used only for application generated requests.  Loader generated requests us the <a href="#user-content-hasenc"><code>hasEnc</code></a> query arg for this purpose.</td>
				<td>
					dojo.httptransport</td>
			</tr>
			<tr>
				<td>
					<strong>hasEnc</strong></td>
				<td><a name="hasenc"></a>
					Specifies an encoded representation of the features defined on the client.  The encoding is used to reduce the amount of space needed to represent the data.  Used only by loader generated requests.</td>
				<td>
					dojo.httptransport</td>
			</tr>
			<tr>
				<td>
					<p>
						<strong>hasBranching</strong></p>
					<p>
						alias=<strong>hb</strong></p>
				</td>
				<td><a name="hasbranching"></a>
					This query arg corresponds to the <a href="The-loader-extension-config#user-content-hasbranching"><code>hasBranching</code></a> loader extension config property.  Values may be one of <code>true</code>, <code>false</code>, <code>1</code> or <code>0</code>.</td>
				<td>
					dojo.httptransport</td>
			</tr>
			<tr>
				<td>
					<p>
						<strong>optimize</strong></p>
					<p>
						alias=<strong>opt</strong></p>
				</td>
				<td><a name="optimize"></a>
					This query arg corresponds to the <a href="The-loader-extension-config#user-content-optimize"><code>optimize</code></a> loader extension config property.  Values may be one of <code>simple</code>, <code>whitespace</code>, or <code>none</code>.</td>
				<td>
					dojo.httptransport</td>
			</tr>
			<tr>
				<td>
					<p>
						<strong>expandRequire</strong></p>
					<p>
						alias=<strong>re</strong></p>
				</td>
				<td>
				<a name="expandRequire"></a>
					This query arg corresponds to the <a href="The-loader-extension-config#user-content-expandrequire"><code>expandRequire</code></a> loader extension config property.  Values may be one of <code>true</code>, <code>false</code>, <code>1</code>, <code>0</code>, or <code>log</code>.</td>
				<td>
					dojo.httptransport</td>
			</tr>
			<tr>
				<td>
					<p>
						<strong>showFilenames</strong></p>
					<p>
						alias=<strong>fn</strong></p>
				</td>
				<td><a name="showfilenames"></a>
					This query arg corresponds to the <a href="The-loader-extension-config#user-content-showfilenames"><code>showFilenames</code></a> loader extension config property.  Values may be one of <code>true</code>, <code>false</code>, <code>1</code> or <code>0</code>.</td>
				<td>
					dojo.httptransport</td>
			</tr>
			<tr>
				<td>
					<p>
						<strong>noCache</strong></p>
					<p>
						alias=<strong>nc</strong></p>
				</td>
				<td><a name="nocache"></a>
					This query arg corresponds to the <a href="The-loader-extension-config#user-content-nocache"><code>noCache</code></a> loader extension config property.  Values may be one of <code>true</code>, <code>false</code>,<code>1</code> or <code>0</code>.</td>
				<td>
					dojo.httptransport</td>
			</tr>
			<tr>
				<td>
					<strong>locs</strong></td>
				<td><a name="locs"></a>
					Specifies the locales that locales to be included in the response.  See [i18n resource consolidation](i18n-resource-consolidation) for details on how this query arg is used.
				</td>
				<td>
					dojo.httptransport</td>
			</tr>
			<tr>
				<td>
					<strong>configVarName</strong></td>
				<td><a name="configvarname"></a>
					Specifies the name of the config var used for the loader config.  The default is `require`.  This parameter may be used to specify an alternate config var name if something other than `require` is used.  This information is needed only for the initial request that loads the loader config and the loader.  It is used to help the Aggregator locate the loader config `deps` property so that it can expand the module list specified in the `deps` property to include nested dependencies.  See <a href="Require-list-expansion">Require list expansion</a> for more details.</td>
				<td>
					&nbsp;</td>
			</tr>
			<tr>
				<td>
					<strong>inlineImports</strong></td>
				<td>
					A debugging aid to disable inlining of CSS imports for the request.  See <a href="CSS-Optimizations">CSS Optimizations</a>.  Values may be one of <code>true</code>, <code>false</code>, <code>1</code> or <code>0</code>, although specifying <code>true</code> or <code>1</code>has the same effect as not specifying anything.</td>
				<td>
					<p>
						default.modulebuilders</p>
					<p>
						(CSSModuleBuilder)</p>
				</td>
			</tr>
			<tr>
				<td>
					<strong>inlineImages</strong></td>
				<td>
					A debugging aid to disable inlining of images in CSS files for the request.  See <a href="CSS-Optimizations">CSS Optimizations</a>  Values may be one of <code>true</code>,<code>false</code>, <code>1</code> or <code>0</code>, although specifying <code>true</code> or <code>1</code> has the same effect as not specifying anything.</td>
				<td>
					<p>
						default.modulebuilders</p>
					<p>
						(CSSModuleBuilder)</p>
				</td>
			</tr>
		</tbody>
	</table>