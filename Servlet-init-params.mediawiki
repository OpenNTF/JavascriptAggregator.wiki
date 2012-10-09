Servlet specific options may be specified using servlet init-params in the plugin.xml used to define the servlet as in the following example:
<span style="color:red">
<pre>
    &lt;extension point="org.eclipse.equinox.http.registry.servlets"&gt;
        &lt;servlet alias="/testaggr" class="<strong>com.ibm.jaggr.service.impl.AggregatorImpl</strong>"&gt;
            &lt;init-param name="config" value="testaggr-config.js"/&gt;
        &lt;/servlet&gt;
    &lt;/extension&gt;
</pre>
</span>
JAGGR supports the following servlet init-params:
		<table align="left" border="1" cellpadding="1" cellspacing="1" style="width: 99%;">
			<thead>
				<tr>
					<th scope="col" style="width: 100px;">
						Name</th>
					<th scope="col">
						Description</th>
				</tr>
			</thead>
			<tbody>
				<tr>
					<td>
						<strong>config</strong></td>
					<td>
						This init-param is required and has no default value.&nbsp; It specifies the name of the <a href="/wikis/home/wiki/Asynchronous%20Module%20Definition%20%28AMD%29%20Aggregation%20Servlet/page/The%20Server-side%20AMD%20Config%20file" lconnwikimacro="wikilink" lconnwikiparamwikipage="The Server-side AMD Config file">server-side AMD config</a> file.</td>
				</tr>
				<tr>
					<td>
						<strong>modulebuilders</strong></td>
					<td>
						Specifies the id of an extension implementing the <strong>com.ibm.jaggr.service.modulebuilders </strong>extension point that is used by the application.&nbsp; More than one <strong>modulebuilders</strong> init-param may be specified.&nbsp; If none are specified, then the <strong>default.modulebuilders </strong>extension defined in JAGGR's plugin.xml is used.&nbsp; See <a href="/wikis/home/wiki/Asynchronous%20Module%20Definition%20%28AMD%29%20Aggregation%20Servlet/page/Extensibility" lconnwikimacro="wikilink" lconnwikiparamwikipage="Extensibility">Extensibility</a> for a description of module builder extensions.</td>
				</tr>
				<tr>
					<td>
						<strong>resourcefactories</strong></td>
					<td>
						Specifies the id of an extension implementing the <strong>com.ibm.jaggr.service.resourcefactries </strong>extension point that is used by the application.&nbsp; More than one <strong>resourcefactories </strong>extension may be specified.&nbsp; If none are specified, then the <strong>default.modulebilders</strong> extension defined in JAGGR's plugin.xml is used.&nbsp; See <a href="/wikis/home/wiki/Asynchronous%20Module%20Definition%20%28AMD%29%20Aggregation%20Servlet/page/Extensibility" lconnwikimacro="wikilink" lconnwikiparamwikipage="Extensibility">Extensibility</a> for a description of resource factory extensions.</td>
				</tr>
				<tr>
					<td>
						<strong>httptransport</strong></td>
					<td>
						Specifies the id of an extension implementing the <strong>com.ibm.jaggr.service.httptransport </strong>extension point that is used by the application.&nbsp; If not specified, the <strong>dojo.httptransport</strong> extension defined in JAGGR's plugin.xml is used.&nbsp; See <a href="/wikis/home/wiki/Asynchronous%20Module%20Definition%20%28AMD%29%20Aggregation%20Servlet/page/Extensibility" lconnwikimacro="wikilink" lconnwikiparamwikipage="Extensibility">Extensibility</a> for a description of http transport extensions.</td>
				</tr>
				<tr>
					<td>
						<strong>maxlayercacheentries</strong></td>
					<td>
						<p>
							Specifies the maximum allowed number of layer cache entries. The default value is -1, which specifies no limit.</p>
						<p>
							This parameter is intended to guard against possible DOS attacks which might attempt to consume all available disk space on the server by methodically sending requests for layers with random combinations of modules.&nbsp; By specifying an upper limit on the number of layer cache entries, this situation can be avoided.</p>
						<p>
							The current implementation simply starts rejecting requests which attempt to add to the layer cache once the limit is reached.&nbsp; We intend to enhance the cache manager in a future release to allow specification of a maximum cache size in bytes, with the cache manager employing an LRU algorithm to age out stale cache entries when the maximum cache size is reached.</p>
					</td>
				</tr>
			</tbody>
		</table>