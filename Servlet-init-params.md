Servlet specific options may be specified using servlet init-params in the plugin.xml used to define the servlet as in the following example:
<pre>
    &lt;extension point="org.eclipse.equinox.http.registry.servlets"&gt;
        &lt;servlet alias="/testaggr" class="<strong>com.ibm.jaggr.service.impl.AggregatorImpl</strong>"&gt;
            &lt;init-param name="config" value="testaggr-config.js"/&gt;
        &lt;/servlet&gt;
    &lt;/extension&gt;
</pre>
The Aggregator supports the following servlet init-params:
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
						This init-param is required and has no default value.&nbsp; It specifies the name of the [server-side AMD config](wiki/server-side%2FAMD%2Fconfig) file.</td>
				</tr>
				<tr>
					<td>
						<strong>modulebuilders</strong></td>
					<td>
						Specifies the id of an extension implementing the <strong>com.ibm.jaggr.service.modulebuilders </strong>extension point that is used by the application.&nbsp; More than one <strong>modulebuilders</strong> init-param may be specified.&nbsp; If none are specified, then the <strong>default.modulebuilders </strong>extension defined in the Aggregator's plugin.xml is used.&nbsp; See [Extensibility](wiki/Extensibility) for a description of module builder extensions.</td>
				</tr>
				<tr>
					<td>
						<strong>resourcefactories</strong></td>
					<td>
						Specifies the id of an extension implementing the <strong>com.ibm.jaggr.service.resourcefactries </strong>extension point that is used by the application.&nbsp; More than one <strong>resourcefactories </strong>extension may be specified.&nbsp; If none are specified, then the <strong>default.modulebilders</strong> extension defined in the Aggregator's plugin.xml is used.&nbsp; See [Extensibility](wiki/Extensibility) for a description of resource factory extensions.</td>
				</tr>
				<tr>
					<td>
						<strong>httptransport</strong></td>
					<td>
						Specifies the id of an extension implementing the <strong>com.ibm.jaggr.service.httptransport </strong>extension point that is used by the application.&nbsp; If not specified, the <strong>dojo.httptransport</strong> extension defined in the Aggregator's plugin.xml is used.&nbsp; See [Extensibility](wiki/Extensibility) for a description of http transport extensions.</td>
				</tr>
				<tr>
					<td>
						<strong>maxlayercacheentries</strong></td>
					<td>
							Specifies the maximum allowed number of layer cache entries. The default value is -1, which specifies no limit.
							This parameter is intended to guard against possible DOS attacks which might attempt to consume all available disk space on the server by methodically sending requests for layers with random combinations of modules.  By specifying an upper limit on the number of layer cache entries, this situation can be avoided.

							The current implementation simply starts rejecting requests which attempt to add to the layer cache once the limit is reached.  We intend to enhance the cache manager in a future release to allow specification of a maximum cache size in bytes, with the cache manager employing an LRU algorithm to age out stale cache entries when the maximum cache size is reached.
					</td>
				</tr>
                                <tr>
                                        <td>
                                                <strong>options</strong></td>
                                        <td>
                                                        Specifies the filename of the properties file containing Aggregator <a href="Options">options</a>.  If not specified, the default options file is aggregator.properties in the home directory of the user that launched the server.
                                        </td>
                                </tr>
			</tbody>
		</table>