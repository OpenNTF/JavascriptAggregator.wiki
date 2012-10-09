Servlet specific options may be specified using servlet init-params in the plugin.xml used to define the servlet as in the following example:

<pre>
    &lt;extension point="org.eclipse.equinox.http.registry.servlets"&gt;<br>
        &lt;servlet alias="/testaggr" class="<strong>com.ibm.jaggr.service.impl.AggregatorImpl</strong>"&gt;<br>
            &lt;init-param name="config" value="testaggr-config.js"/&gt;<br>
        &lt;/servlet&gt;<br>
    &lt;/extension&gt;
</pre>

JAGGR supports the following servlet init-params: