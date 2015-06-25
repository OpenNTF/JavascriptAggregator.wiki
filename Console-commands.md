When the Aggregator bundle is activated, it registers a CommandProvider that responds to commands entered in the OSGi console beginning with the token 'aggregator'.  The CommandProvider supports the following commands:

<em>Note: The Aggregator supports the use of the felix gogo command processor if it is available.  When using this command processor, the syntax for invoking Aggregator commands is slightly different, using a colon instead of a space between the service identifier (aggregator) and the command token.  For example, the command to list the active servlets would be</em> <code>aggregator:list</code> <em>instead of</em> <code>aggregator list</code>. 
		<table align="left" border="1" cellpadding="1" cellspacing="1" style="width: 99%">
			<thead>
				<tr>
					<th scope="col">
						Command</th>
					<th scope="col">
						Description</th>
				</tr>
			</thead>
			<tbody>
				<tr>
					<td style="width: 400px;">
						<strong><code>aggregator help</code></strong></td>
					<td>
						Displays a list of Aggregator commands and their function</td>
				</tr>
				<tr>
					<td>
						<strong><code>aggregator list</code></strong></td>
					<td>
						Lists the names of the currently active servlets.  In order for a servlet to be a member of this list, it must have been started.</td>
				</tr>
				<tr>
					<td>
						<strong><code>aggregator reloadconfig &lt;<em>servlet</em>&gt;</code></strong></td>
					<td>
						Reloads the server-side AMD config for the specified servlet.</td>
				</tr>
				<tr>
					<td>
						<strong><code>aggregator validatedeps &lt;<em>servlet</em>&gt; [clean] </code></strong></td>
					<td><a name="validatedeps"></a>
						Validates the module dependency graph by by scanning module last modified dates looking for new/removed/modified modules and updates the dependency graph as needed.&nbsp; If the clean parameter is specified, then the dependency graph is built from scratch and all the modules will be opened and parsed to determine each module's dependencies.</td>
				</tr>
				<tr>
					<td>
						<strong><code>aggregator getdeps &lt;<em>servlet</em>&gt; &lt;<em>module</em>&gt; [&lt;<em>feature list</em>&gt;]</code></strong></td>
					<td><a name="getdeps"></a>
						Lists the expanded set of dependencies for the specified module on the specified servlet.&nbsp; If a feature list is specified, then the feature list will be used in resolving module dependency chains involving modules using the has! loader plugin.&nbsp; Features are specified as a comma separated list of feature names.&nbsp; If the feature name is preceded by a !, then the feature value is false, otherwise, the value is true.</td>
				</tr>
				<tr>
					<td><a name="clearcache"></a>
						<strong><code>aggregator clearcache &lt;<em>servlet</em>&gt;</code></strong></td>
					<td>
						Clears the Aggregator cache for the specified servlet.</td>
				</tr>
				<tr>
					<td><a name="dumpcache"></a>
						<strong><code>aggregator dumpcache &lt;<em>servlet</em>&gt; &lt;<em>regexp</em>&gt;</code></strong></td>
					<td>
						Dumps details about the Aggregator cache for the specified servlet.&nbsp; If a regular expression is specified, then only cache entries matching the regular expression will be displayed.</td>
				</tr>
				<tr>
					<td>
						<strong><code">aggregator getoptions &lt;servlet&gt;</span></strong></td>
					<td>
						Lists the currently defined Aggregator options and their values.</td>
				</tr>
				<tr>
					<td>
						<strong><code>aggregator setoption &lt;servlet&gt; &lt;<em>propname</em>&gt; &lt;<em>propvalue</em>&gt;</code></strong></td>
					<td><a name="setoption"></a>
						Sets the specified option to the specifaied value.&nbsp; The new value is persisted to aggregator.properties in the home directory of the user that launched the server, and so will persist across server restarts.</td>
				</tr>
				<tr>
					<td>
						<strong><code>aggregator getconfig &lt;servlet&gt;</code></strong></td>
					<td>
						Displays the string representation of the evaluated <a href="The-Server-side-AMD-Config-file">server-side config</a></td>
				</tr>
				<tr>
					<td>
						<strong><code>aggregator processrequesturl &lt;servlet&gt; &lt;query-args&gt;</code></strong></td>
					<td><a name="processrequesturl"></a>
						<p>Processes the request with the specified query args as if the request had been issued via HTTP to the servlet.  The query args are specified without the leading '?'.  The reply from this command is the HTTP status of the response.  This command is provided in order to facilitate the generation of a [cache-primer bundle](Caching#the-cache-primer-bundle) by build automation, avoiding the need to stand up an HTTP client in order to process the requests.
</p><p>This command was introduced in version 1.3</p></td>
				</tr>
				<tr>
					<td>
						<strong><code>aggregator createcachebundle &lt;servlet&gt; &lt;bundle-symbolic-name&gt; &lt;bundle-filename&gt;</code></strong></td>
					<td><a name="createcachebundle"></a>
						<p>Creates a [cache-primer bundle](Caching#the-cache-primer-bundle) with the specified symbolic name at the specified file location.  The bundle will contain the contents of the Aggregator cache at the time that the command is issued.
</p><p>This command was introduced in version 1.3</p></td>
				</tr>		</table>
_Note: some implementations of the OSGi servlet bridge delay activation of servlet bundles until after the first HTTP request directed to the servlet is received.  If the aggregator does not seem to be responding to console commands, try sending a request to an aggregator servlet to activate the bundle.  Alternatively, you can use the start console command to activate the aggregator._