One of the most common reasons for extra Aggregator requests when loading an application is that features that are referenced using the has loader plugin are not defined at the time that the require expansion is being performed.  When this occurs, the aggregator skips the module identifier referencing the undefined feature and does not expand any of that identifier's dependencies.  When this occurs, the has plugin will be evaluated by the loader on the client at the time that the require call is executed, but because the expanded dependencies for the identifier are not included in the require call's expanded dependency list, those dependencies will not be discovered until the module module is loaded.  This can result in one or more follow-on requests as newly discovered dependencies are iteratively loaded and more dependencies are discovered.

One reason for undefined features when performing require list expansion is that the feature is conditionally defined.  For example, consider the following code:
<pre>
if (document.all) {
    has.add("ie", true);
}
</pre>
Because the feature "ie" is not defined when the expression evaluates to false, any module identifiers that use the has plugin with this feature will not be expanded when performing require list expansion because a value for the "ie" feature will not be included in the feature set sent with the request.  To avoid this situation, it is better to always define the feature as in the following example:
<pre>
has.add("ie", !!document.all);
</pre>
Another reason that a feature may not be defined when performing require list expansion is that the code which defines the feature has not been run yet.  The code to define the feature may be included in a module that is part of the current request, for example.

To avoid the cascade of extra requests resulting from dependency discovery when features referenced by the has loader plugin are not defined at the time that require list expansion is performed, the aggregator could expand both branches of the conditional, conditionalizing the expanded dependencies for each branch using the has plugin.  Consider the following require call:
<pre>
require(["has!foo?foo:bar"],
</pre>
If the feature "foo" is defined when the aggregator performs require list expansion on this require call, then the require list will be expanded to include the expanded dependencies for either the module foo, or the module bar.  If the feature "foo" is not defined, then the aggregator can include in the require list the expanded dependencies for both modules, prefixing each expanded dependency with the has plugin conditional for the expanded branch.  For example, if the define function for the module foo is as follows:
<pre>
define(["foodep1", "foodep2"],
</pre>
and the define function for the module bar is as follows:
<pre>
define(["bardep1", "bardep2"],
</pre>
then the expanded dependencies for the require call above would be as follows:
<pre>
require(["has!foo?foo:bar", "has!foo?foodep1", "has!foo?foodep2", "has!foo?:bardep1", "has!foo?:bardep2"],
</pre>
Of course, the branched dependencies may themselves use the has plugin for the same or other features, so the aggregator must be able to combine the has features into nested has conditionals, detecting merged branches, redundant conditionals and mutually exclusive conditionals, and optimizing the plugin expressions or eliminating the dependency as appropriate.  The aggregator should also detect that if any module is unconditionally part of the expanded dependency list, then any expanded dependencies that conditionally require the module may be omitted.

While use of this feature will likely further increase the size of the aggregated response over normal require list expansion, it is often the case that network latency is more of an issue than bandwidth, and eliminating extra HTTP requests more than makes up for the additional code size.  It is also worth noting that expanded require lists contain many repeated patterns, lending themselves to effective compression using gzip encoding.  The proposed feature [(Proposed) Mitigating the impact of require list expansion with expanded module list consolidation](%28Proposed%29-Mitigating-the-impact-of-require-list-expansion-with-expanded-module-list-consolidation) could also help with reducing the impact on code size.