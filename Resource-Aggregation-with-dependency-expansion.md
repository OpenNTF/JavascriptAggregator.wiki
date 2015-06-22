The Aggregator, as its name implies, aggregates requests for multiple resources (JavaScript, CSS, HTML, etc.) into a single HTTP response.  The Aggregator can also expand the AMD module dependencies of the requested resources to include them in the response before the loader asks for them.  This can help to reduce or eliminate the cascade of requests caused by dependency discovery on the client.

There are two basic types of Aggregator requests: 

* Application generated requests used to load the application's bootstrap layer, usually invoked from the landing page (e.g. index.html).
* Loader generated requests. 

Application generated requests may include non-AMD resources (using the `scripts` URL parameter) such as the AMD loader, the loader config, and any other non-AMD scripts.  AMD modules to be included in the application's bootstrap layer are specified by the `deps` and `preloads` URL parameters.  The responses for application generated requests are expanded to include the expanded dependencies for the AMD modules specified using the `deps` and `preloads` URL parameters.

Loader generated requests are initiated by a call to the AMD loader's `require()` function.  The modules specified in the require call's dependency array will be requested from the Aggregator and included in the response.  The expanded dependencies of the modules specified in the require call's dependency array (excluding modules previously delivered to the client) may also be included in the response.

The Aggregator supports two approaches for performing dependency expansion of loader generated requests; [Server-side layer expansion](Server-side-layer-expansion) and [Require list expansion](Require-list-expansion).  Each of these approaches has their own advantages and disadvantages.  

##Require-list expansion vs. Server-side layer expansion

[Require list expansion](Require-list-expansion) is the most flexible approach because it allows the AMD loader to remain in charge of determining which modules get loaded and when.  This is most important when issuing multiple, concurrent requests (e.g. when `require` is called before a previously outstanding `require` call has completed).  With [Server-side layer expansion](server-side-layer-expansion), this situation can lead to extra requests and multipleDefine loader errors when responses arrive in a different order than than they were requested.  This is why the [`i18nSplit`](The-loader-extension-config#user-content-i18nsplit) loader extension config parameter is only supported when using require list expansion.

The downside to require list expansion is that it unavoidably results in expansion of the application code.  For certain usage patterns this expansion can be significant.  One of the more problematic usage patterns includes heavy use of the `has!` loader plugin to conditionally load modules where the feature conditionals used in the plugin expression are not defined when the expansion takes place, thereby invoking [has! plugin branching](Require-list-expansion#has-plugin-branching-in-require-list-expansion).  Excessive use of has! plugin branching can result in bloating of expanded require lists and high CPU utilization on the server.
