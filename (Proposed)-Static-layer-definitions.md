Static layers are pre-defined groups of modules that are loaded as a unit.  It may often be desirable to load some parts of your application as static layers so that they can be more readily cached by browser and third party caches.  Static layers are more easily cached than dynamically generated layers because the layer content, and hence, the URL to request the layer, is more constant (assuming the feature set on the browser remains constant).

## Defining static layers

Static layers are defined in the [server-side AMD config](The-Server-side-AMD-Config-file) using the layers property.  The layers property is an array of layer name/array pairs.  The layer name specifies the name of the module that defines the layer.  A layer module is no different than any other module, except that it usually doesn't contain any executable code other than the define() function that specifies the layer's dependencies.  The layer consists of all of the module's declared and nested dependencies, minus the dependencies specified by the array.  The array specifies the list of modules who's declared and nested dependencies should be excluded from the current layer.  Following is an example of a layer definition:
<pre>
layers: {
    dijit/_base: [],
    myApp/mail: ['dijit/_base'],
    myApp/calendar: ['dijit/_base']
};
</pre>
The above example defines three static layers.  The first, dijit/_base, includes all of the declared and nested dependencies specified by the module dijit/_base.  The last two define static layers that exclude the modules contained in the dijit/_base layer.  Note that the excludes array can also contain modules that are not defined to be static layers.

## How static layers work

When the client-side component of the aggregator receives a request from the loader for a module that has been defined to be a static layer, the client-side aggregator component will by-pass the dynamic layer assembly process and immediately send a request to the aggregator for the requested layer. 

When the aggegator servlet receives a request for a static layer, it will determine the declared and nested dependencies for the layer, minus any layer excludes that have been specified in the layer definition, and assemble a layer for the remaining modules.  This assembly of modules will be returned to the client as the response.
