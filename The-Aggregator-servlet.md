The Aggregator is an implementation of the javax.servlets.HttpServlet interface, but it does not define a servlet.  You define the servlet for your application, along with the <a href="The-server-side-AMD-config file">server-side AMD configuration</a> for your application.  The servlet is defined in the OSGi bundle for your application using the [org.eclipse.equinox.http.registry.servlets](http://help.eclipse.org/juno/index.jsp?topic=%2Forg.eclipse.platform.doc.isv%2Freference%2Fextension-points%2Forg_eclipse_equinox_http_registry_servlets.html) extension point, specifying [com.ibm.jaggr.service.impl.AggregatorImpl](../blob/master/jaggr-service/src/main/java/com/ibm/jaggr/service/impl/AggregatorImpl.java) as the implementing class, and specifying the server-side AMD config file using the **config** <a href="Servlet-init-params">servlet init-param</a> as in the following example:

    <extension point="org.eclipse.equinox.http.registry.servlets">
        <servlet alias="/aggr" class="com.ibm.jaggr.service.impl.AggregatorImpl">
            <init-param name="config" value="aggr-config.js"/>
        </servlet>
    </extension>
