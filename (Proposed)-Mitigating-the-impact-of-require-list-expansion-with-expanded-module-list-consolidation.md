[Require list expansion](Require-list-expansion] is an effective technique to reduce the number of HTTP requests needed to load JavaScript and other resources for an application, but it does have the drawback of increasing the size of the JavaScript code.  The Aggregator tries to minimize the impact of require list expansion on code size by trimming the expanded require lists to exclude the expanded dependencies of enclosing require() and define() closures, as well as excluding the expanded dependencies specified by the **deps** property in the [server-side AMD config](The-Server-side-AMD-Config-file).  Because expanded require lists contain a lot of repeated patterns, gzip encoding of the response also helps.  This section proposes an expanded module list consolidation technique that the Aggregator could employ to further mitigate the impact of require list expansion on code size.

Currently, the module dependencies specified by a require() call are expanded to include the nested dependencies in-line.  So, for example, if a require() call specifies the dependent modules "moduleA" and "moduleB":
<pre>
require(["moduleA", "moduleB"], function(moduleA, moduleB) {
</pre>
and the expanded dependencies for moduleA and moduleB include modules C, D and E, then the JavaScript code after require list expansion will be as follows:
<pre>
require(["moduleA", "moduleB", "moduleC", "moduleD", "moduleE"], function(moduleA, moduleB) {
</pre>
When this type of expansion is repeated for all the require calls in an application, it can result in a lot of redundant listing of the same modules.

Using the module list consolidation technique proposed here, require lists would not be expanded inline. Instead, the expanded require lists for the require calls in a module would be saved as meta-data with the cached module when it is built by the Aggregator.  The expanded module lists may be saved as a JSON object, or a serialized Java object.  It doesn't really matter how the data is saved.  The point is that the expanded module lists for the require calls are kept separate from the minified module for further processing by the layer manager.  The require calls in the module are modified as in the following example:
<pre>
require(["moduleA", "moduleB"].concat(%%exp1%%), function(moduleA, moduleB) {
</pre>
where "%%exp1%%" is distinctive string that can easily be searched for using a regular expression (the numeric part of the string is incremented for each require call that occurs within the module and corresponds to the array index of the expanded require list that is stored externally to the module).

When the layer manager assembles a collection of modules for a response, it will analyze the collection of expanded module names for all of the require calls for the modules in the layer, and it will define JavaScript variables for groupings of these module names.  The groupings are determined based on the frequency and commonality of the names as they occur in the expansion lists.  So, for example, in the very simple case of the require call above occurring in multiple modules within the same layer, the layer manager would emit the following JavaScript variable to the response (enclosing the entire response within a containing closure so as not to pollute the global namespace):
<pre>
(function() {
   var __$layer1$ = ["moduleC", "moduleD", "moduleE"];
   .
   .
})();
</pre>
And the modules would be modified using simple regular expression replacement functions as follows:
<pre>
require(["moduleA", "moduleB"].concat(__$layer1$), function(moduleA, moduleB) {
</pre>
More complex cases may be handled by defining name grouping as concatenations that include previously defined groupings, and the require calls themselves may include chained .concat() calls in cases where one or more module names are used only by a single require list expansion, as in the following:
<pre>
require(["moduleA", "moduleB"].concat(["foo"].concat(__$layer1$)), function(moduleA, moduleB) {
</pre>
Because we are injecting variable names into JavaScript code, we need to use cryptic variable names that are unlikely to conflict with names that the application may use, or that the compiler may use, and we need to provide a way for the developer to change the names in case collisions do occur.

Another advantage to this approach is that it allows the layer manager to trim the expanded require lists to exclude all of the modules comprising the layer being build, plus all of those module's dependencies.  This can't be done when the expanded require lists are baked into the module builds because it would make the module builds layer specific, preventing them from being reused in other layers that may contain some of the same modules.

### Design details

Although this type of list consolidation is, in principle, very similar to what is performed by compression algorithms such as gzip encoding, the Aggregator is able to use its knowledge of the context of the require() calls in order to achieve better results than any compression algorithm could.  This is because the Aggregator can re-order module names in order to achieve optimal list groupings, and it can use its knowledge of previously resolved dependencies to optimize list groupings by potentially including modules that are known to be already loaded for some require() calls in order to minimize the number of unique lists that are needed.  For an example of the later, consider the case of the following two require() calls the occur within two separate modules that are to be combined into a layer:
<pre>
define("moduleA", ["foo"], function(foo) {
   require(["bar"], function(bar) {
      .
   });
});

define("moduleB", [], function() {
   require(["foo", "bar"], function(foo, bar) {
      .
   });
});
</pre>
And suppose further that module foo depends on modules a, b and c while module bar depends on x, y and z.  Without considering already resolved dependencies, the layer would attempt to consolidate the expanded module name lists as follows:
<pre>
(function() {
   var __$layer1$ = ["a", "b", "c"],
       __$layer2$ = ["x", "y", "z"].concat(__$layer1$);

   define("moduleA", ["foo"], function(foo) {
      require(["bar"].concat(__$layer1$), function(bar) {
         .
      });
   });
   define("moduleB", [], function() {
      require(["foo", "bar"].concat(__$layer2), function(foo, bar) {
         .
      });
   });
})();
</pre>
However, using the knowledge that the require() call in moduleA is contained within a define() call that specifies foo as a dependency, we can surmise that foo and all of its nested dependencies have been loaded when require() is called, so including foo's dependencies in the list of expanded dependencies that are passed to the require call in moduleA will have no affect.  This allows us to rewrite the output using the more consice form:
<pre>
(function() {
   var __$layer1$ = ["a", "b", "c", "x", "y", "z"];

   define("moduleA", ["foo"], function(foo) {
      require(["bar"].concat(__$layer1$), function(bar) {
         .
      });
   });
   define("moduleB", [], function() {
      require(["foo", "bar"].concat(__$layer1), function(foo, bar) {
         .
      });
   });
})();
</pre>
Note that there is no penalty for including the extra module names in moduleA's require call because all of those modules have already been loaded and the loader will not request them from the server again.

Now suppose that the layer being assembled happens to include the module bar.  or else includes a module who's nested dependencies include the module bar.  This means that any expanded require lists in the layer being assembled do not need to specify bar's dependencies because they will have already been loaded.  This allows us to omit bar's dependencies from the expanded require list in the example, yielding the following result:
<pre>
(function() {
   var __$layer1$ = ["a", "b", "c"];

   define("moduleA", ["foo"], function(foo) {
      require(["bar"], function(bar) {
         .
      });
   });
   define("moduleB", [], function() {
      require(["foo", "bar"].concat(__$layer1), function(foo, bar) {
         .
      });
   });
})();
</pre>