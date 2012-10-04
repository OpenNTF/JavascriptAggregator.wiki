JAGGR uses the [Google Closure Compiler](https://w3-connections.ibm.com/wikis/home/wiki/Asynchronous%20Module%20Definition%20%28AMD%29%20Aggregation%20Servlet/page/Google%20Closure%20Compiler) to perform JavaScript minification of .js modules, including:
* Removal of comments, white-space and unneeded block delimiters
* Renaming of local and function variables to use shorter names
* Dead code removal
* Code re-organization (e.g. changing if-then-else blocks to use tertiary operator).

JAGGR uses the Closure Compiler's simple optimization level for JavaScript optimizations.  You can optionally specify an optimization level of whitespace only for debugging by setting optimize="whitespace" in the loader extension config.  This will cause the compiler to remove comments and whitespace, but not rename any variables.  Setting the optimization level "none" removes all optimization, by-passing the compiler, but this has the effect of disabling code trimming using has.js feature detection, as well as require list expansion, since both of these features depend on functionality provided by the compiler.
