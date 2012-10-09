Servlet specific options may be specified using servlet init-params in the plugin.xml used to define the servlet as in the following example:
<pre>
    &lt;extension point="org.eclipse.equinox.http.registry.servlets"&gt;
        &lt;servlet alias="/testaggr" class="<strong>com.ibm.jaggr.service.impl.AggregatorImpl</strong>"&gt;
            &lt;init-param name="config" value="testaggr-config.js"/&gt;
        &lt;/servlet&gt;
    &lt;/extension&gt;
</pre>
</font>
JAGGR supports the following servlet init-params: