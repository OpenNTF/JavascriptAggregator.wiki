Servlet specific options may be specified using servlet init-params in the plugin.xml used to define the servlet as in the following example:
<pre>
&lt;extension point="org.eclipse.equinox.http.registry.servlets"&gt;
    &lt;servlet alias="/testaggr" class="<strong>com.ibm.jaggr.service.impl.AggregatorImpl</strong>"&gt;
        &lt;init-param name="config" value="testaggr-config.js"/&gt;
    &lt;/servlet&gt;
&lt;/extension&gt;
</pre>
<p>Substitution variables of the form <code>${<i>propertyname</i>}</code> may be used in init-param value strings.  The substitution variables will be resolved using Java system properties, and/or any services implementing the [com.ibm.jaggr.service.IVariableResolver](http://openntf.github.io/JavascriptAggregator/jaggr-core/apidocs/index.html?com/ibm/jaggr/core/IVariableResolver.html) interface that have been registered for the Aggregator.  If the named property cannot be resolved, then the value string is not modified.
<p>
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
					<td><a name="config"></a>
						This init-param is required and has no default value.&nbsp; It specifies the name of the [server-side AMD config](The-Server-side-AMD-config) file.</td>
				</tr>
				<tr>
					<td>
						<strong>modulebuilders</strong></td>
					<td><a name="modulebuilders"></a>
						Specifies the id of an extension implementing the [`com.ibm.jaggr.service.modulebuilder`](Extensibility#comibmjaggrservicemodulebuilder) extension point that is used by the application.&nbsp; More than one `modulebuilders` init-param may be specified.&nbsp; If none are specified, then the `default.modulebuilders` extension defined in the Aggregator's [plugin.xml](../blob/master/jaggr-service/plugin.xml) is used.</td>
				</tr>
				<tr>
					<td>
						<strong>resourcefactories</strong></td>
					<td><a name="resourcefactories"></a>
						Specifies the id of an extension implementing the [`com.ibm.jaggr.service.resourcefactory`](Extensibility#comibmjaggrserviceresourcefactory) extension point that is used by the application.&nbsp; More than one `resourcefactories` extension may be specified.&nbsp; If none are specified, then the `default.modulebilders` extension defined in the Aggregator's [plugin.xml](../blob/master/jaggr-service/plugin.xml) is used.&nbsp;</td>
				</tr>
				<tr>
					<td>
						<strong>resourceconverters</strong></td>
					<td><a name="resourceconverters"></a>
						Specifies the id of an extension implementing the [`com.ibm.jaggr.service.resourceconverter`](Extensibility#comibmjaggrserviceresourceconverter) extension point that is used by the application.&nbsp; More than one `resourceconverters` extension may be specified.</td>
				</tr>
				<tr>
					<td>
						<strong>serviceproviders</strong></td>
					<td><a name="serviceproviders"></a>
						Specifies the id of an extension implementing the [`com.ibm.jaggr.service.serviceprovider`](Extensibility#comibmjaggrserviceserviceprovider) extension point that is used by the application.&nbsp; More than one `serviceproviders` extension may be specified.&nbsp;</td>
				</tr>
				<tr>
					<td>
						<strong>httptransport</strong></td>
					<td><a name="httptransport"></a>
						Specifies the id of an extension implementing the [`com.ibm.jaggr.service.httptransport`](Extensibility#comibmjaggrservicehttptransport) extension point that is used by the application.&nbsp; If not specified, the `dojo.httptransport` extension defined in the Aggregator's [plugin.xml](../blob/master/jaggr-service/plugin.xml) is used.&nbsp;</td>
				</tr>
				<tr>
					<td>
						<strong>maxlayercachecapacity_mb</strong></td>
					<td>
							<p>Specifies the maximum layer cache capacity in mega-bytes of on-disk storage space.  The default value is 500.
							<p>This parameter is intended to guard against possible DOS attacks which might attempt to consume all available disk space on the server by methodically sending requests for layers with arbitrary combinations of modules.  By specifying an upper limit on the size of the cache, the worst effects of this type of attack (running the server out of disk space) can be avoided.  The Aggregator uses a LRU algorithm for evicting cache entries when the maximum capacity is reached.
					</td>
				</tr>
                                <tr>
                                        <td>
                                                <strong>options</strong></td>
                                        <td><a name="options"></a>
                                                        Specifies the filename of the properties file containing Aggregator <a href="Options">options</a>.  If not specified, the default options file is aggregator.properties in the home directory of the user that launched the server.
                                        </td>
                                </tr>
                                <tr>
                                        <td>
                                                <strong>alias</strong></td>
                                        <td><a name="alias"></a>
                                                Defines an alias for the aggregator servlet, relative to the root of the aggregator servlet as specified by the <code>alias</code> attribute of the servlet definition.  For example, if the servlet alias is <code>/jaggr</code> and the servlet definition contains an init-param with a name of <code>alias</code> and a value of <code>/aliased/jaggr</code>, then the aggregator servlet will respond to URLs with the paths <code>/jaggr</code> and <code>/jaggr/aliased/jaggr</code>.
<p>
This init-param is new in version 1.2
                                        </td>
                                </tr>
                                <tr>
                                        <td>
                                                <strong>resource-id</strong></td>
                                        <td><a name="resource-id"></a>
                                                <p>
Defines a resource identifier name, which is used to define resource paths relative to the aggregator servlet as specified by the <code>alias</code> attribute of the servlet definition.  Resource paths are defined by specifying <code><i>resource-id</i>:alias</code> and <code><i>resource-id</i>:base-name</code> init params for resource paths within the aggregator namespace.  See the sample application's [plugin.xml](../blob/master/jaggr-sample/plugin.xml) for examples of this usage.  Resource paths are used to define the paths to non-aggregated resources within the aggregator's URL namespace, and can be used in conjunction with the [`alias`](#user-content-alias) init-param to define the aggregator and resource paths used by the application in cases where it is convenient to have the aggregator serve both the aggregated and non-aggregated resources for the application.  
<p>
Note that content-type mappings may be provided for resources served by the aggregator by providing a `mime.types` file in the META-INF directory of the bundle that is instantiating the servlet.  The format of this file is defined [here](http://docs.oracle.com/javase/7/docs/api/javax/activation/MimetypesFileTypeMap.html)
<p>
This init-param is new in version 1.2.
                                        </td>
                                </tr>
			</tbody>
		</table>