 The Aggregator may be extended by third-parties to provide additional functionality not available with the base implementation.  Extensions are implemented though the Eclipse extension registry by OSGi bundles providing extensions for the following Aggregator extension points:

## Aggregator Extension-points
<u>com.ibm.jaggr.service.modulebuilder</u>
<pre>
    &lt;extension
           id="default.modulebuilders"
           point="com.ibm.jaggr.service.modulebuilder"&gt;
           &lt;builder extension="js"
               class="com.ibm.jaggr.service.impl.modulebuilder.javascript.I18nModuleBuilder"/&gt;
           &lt;builder extension="js"
               class="com.ibm.jaggr.service.impl.modulebuilder.javascript.JavaScriptModuleBuilder"/&gt;
           &lt;builder extension="css"
               class="com.ibm.jaggr.service.impl.modulebuilder.css.CSSModuleBuilder"/&gt;
           &lt;builder extension="*"
               class="com.ibm.jaggr.service.impl.modulebuilder.text.TextModuleBuilder"/&gt;
   &lt;/extension&gt;
</pre>
The module type is determined by the file type of the module resource (e.g. css, js, html, etc.).  The default module type of '*' is recognized as matching any module type that does not match another registered extension.

Applications specify the id(s) of module builder extension(s) used by the application using one or more **modulebuilders** [servlet init-params]{Servlet-init-params).  If no modulebuilders servlet init-param is specified, then the default.modulebuilders extension defined in the aggregator's plugin.xml is used.

Extension are required to provide an implementation of [com.ibm.jaggr.service.modulebuilder.IModuleBuilder](.)