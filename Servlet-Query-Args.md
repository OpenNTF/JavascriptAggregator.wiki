This section describes the URL query args that are honored by the Aggregator servlet. 

In general, the core Aggregator does not know anything about URL query args.  The Aggregator relies on extensions implementing the **com.ibm.jaggr.service.httptransport** extension point to translate URL query args into request attributes defined by the [com.ibm.jaggr.service.transport.IHttpTransport]() interface.  In addition, module builders (extensions implementing the **com.ibm.jaggr.service.modulebuilder** extension point) may support additional query args.  The table below indicates which extension implements support for which query args.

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
					<strong>modules</strong></td>
				<td>
					Specifies the list of modules being requested.  This may be either a simple list of comma delimited names, or an encoded list which utilizes path folding in order to conserve URL space.  The former is utilized by consumers when specifying the initial list of modules that include the AMD loader.  The latter is used by the transport when requesting modules on behalf of the AMD loader.</td>
				<td>
					dojo.httptransport</td>
			</tr>
			<tr>
				<td>
					<strong>count</strong></td>
				<td>
					Specifies the number of modules being requested  Only needed when <strong>modules</strong> specifies an encoded (path folded) list of module names.</td>
				<td>
					dojo.httptransport</td>
			</tr>
			<tr>
				<td>
					<strong>has</strong></td>
				<td>
					Specifies the comma delimited list of feature names.&nbsp; If the feature is true on the client, then the feature name is specified unadorned.&nbsp; If the feature is false on the client, then the feature name is preceded by a "!" character.</td>
				<td>
					dojo.httptransport</td>
			</tr>
			<tr>
				<td>
					<strong>hashash</strong></td>
				<td>
					Specifies the MD5 hash of the feature set when the feature set is provided in the <strong>has</strong> cookie.  See <a href="https://github.com/OpenNTF/JavascriptAggregator/wiki/Code-trimming-using-has.js-feature-detection#wiki-feature-list-cookie">Sending the feature list in a cookie</a></td>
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
				<td>
					This query arg corresponds to the <strong>optimize</strong> <a href="The-loader-extension-config">loader extension config</a> property.  Values may be one of <code>simple</code>, <code>whitespace</code>, or <code>none</code>.</td>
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
					This query arg corresponds to the <strong>expandRequire</strong> <a href="The-loader-extension-config">loader extension config</a> property.  Values may be one of <code>true</code>, <code>false</code>, <code>1</code> or <code>0</code>.</td>
				<td>
					dojo.httptransport</td>
			</tr>
			<tr>
				<td>
					<p>
						<strong>exportNames</strong></p>
					<p>
						alias=<strong>en</strong></p>
				</td>
				<td>
					This query arg corresponds to the <strong>exportNames</strong><a href="The-loader-extension-config">loader extension config</a> property. Values may be one of <code>true</code>, <code>false</code>, <code>1</code> or <code>0</code>.</td>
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
				<td>
					This query arg corresponds to the <strong>showFilenames</strong> <a href="The-loader-extension-config">loader extension config</a> property.  Values may be one of <code>true</code>, <code>false</code>, <code>1</code> or <code>0</code>.</td>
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
				<td>
					This query arg corresponds to the <strong>noCache</strong> <a href="The-loader-extension-config">loader extension config</a> property.  Values may be one of <code>true</code>, <code>false</code>,<code>1</code> or <code>0</code>.</td>
				<td>
					dojo.httptransport</td>
			</tr>
			<tr>
				<td>
					<strong><a name="required" id="required">required</a></strong></td>
				<td>
					<p>
						Specifies a comma delimited list of module names.  These modules, together with all of the modules' dependencies that do not specify a loader plugin, will be included in the response.  The Aggregator never processes loader plugins (except for the has! plugin), so any expanded dependencies that specify a loader plugin will need to be resolved by the loader on the client and will require additional, loader generated, requests.</p>
					<p>
						This feature is provided for use by application generated URLs that load the AMD loader and loader config.  It is never used in Aggregator generated URLs.  Its purpose is to provide the ability to load, together with the loader itself, a bootstrap layer of modules for the application.</p>
					<p>
						If you require any modules loaded in this manner to be resolved before the first loader generated requests are sent to the Aggregator (for example, a feature sniffing module that defines the feature set used by the application), then that module's expanded dependencies should not include anything that specifies a loader plugin, otherwise, the dependencies for the required module will not be satisfied with the initial request and additional, loader generated, requests will be needed before the required module can be initialized.  The one exception to this rule is the has! plugin will be evaluated if the specified feature is contained in the feature set provided with the request.  If a module id uses the has plugin with a feature that is not included in the feature set provided with the request, then the referenced module will not be loaded and additional, loader generated, requests may be needed to satisfy the module's dependencies.  An easy way to determine the expanded dependencies for a module is to use the <code>aggregator getdeps</code> <a href="Console-commands">console command</a>.</p>
					<p>
						The required modules, and their expanded dependencies, will be added to the response following any modules specified using the <strong>modules</strong> query arg.</p>
				</td>
				<td>
					dojo.httptransport</td>
			</tr>
			<tr>
				<td>
					<strong>configVarName</strong></td>
				<td>
					Specifies the name of the config var used for the loader config.  The default is <strong>require</strong>.  This parameter may be used to specify an alternate config var name if something other than <strong>require</strong> is used.  This information is needed only for the initial request that loads the loader config and the loader.  It is used to help the Aggregator locate the loader config <strong>deps</strong> property so that it can expand the module list specified in the <strong>deps</strong> property to include nested dependencies.  See <a href="Require-list-expansion">Require list expansion</a> for more details.</td>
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