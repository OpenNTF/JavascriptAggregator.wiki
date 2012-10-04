JAGGR provides a CSS module builder for building/minifying CSS files.  This feature may be used in conjunction with a CSS loader plugin which delegates to the text plugin for loading the resource and then inserts the CSS into the browser using a dynamically created style sheet.  An example of such a plugin is provided in the sample application.

The CSS module builder performs the following optimizations on CSS resources (resources who's module names end with .css):

* White-space and comment removal
* Optional inlining of image references using the Data URI Scheme
* Optional inlining of CSS files imported using the @import statement

## CSS module builder config properties

Various options and parameters for controlling the behavior of the CSS module builder are specified using properties in the server-side AMD config file.  The following config properties are recognized by the CSS module builder:
	<table align="left" border="1" cellpadding="1" cellspacing="1" style="margin-bottom: 1em; width: 99%;">
		<thead>
			<tr>
				<th scope="col" style="width: 150px;">
					Name</th>
				<th scope="col">
					Description</th>
			</tr>
		</thead>
		<tbody>
			<tr>
				<td>
					<strong>inlineCSSImports</strong></td>
				<td>
					If the value of this property is "true", then the CSS module builder will recursively inline CSS modules that are imported using the @import directive and perform the necessary rewriting of relative URLs.&nbsp; The default value is false.</td>
			</tr>
			<tr>
				<td>
					<strong>inlinedImageSizeThreshold</strong></td>
				<td>
					If the value of this property is an integer value greater than zero, it specifies the maximum size of image references to inline using the Data URI Scheme.&nbsp; The default value is zero.</td>
			</tr>
			<tr>
				<td>
					<strong>inlineableImageTypes</strong></td>
				<td>
					This property specifies a comma seperated list of image types (filename extension without the leading '.') to inline.&nbsp; The standard image types gif, jpeg, png and tiff are included by default and do not need to be specified here.&nbsp; If you wish additional image types to be inlined, then you must specify them here.</td>
			</tr>
			<tr>
				<td>
					<strong>inlinedImageIncludeList</strong></td>
				<td>
					A comma separated list of image names (may include the '?' and '*' wildcard characters) listing the names of images that should be inlined.&nbsp; If this config property is specified, then only images listed in this list that are not also listed in inlinedImageExcludeList will be inlined.</td>
			</tr>
			<tr>
				<td>
					<strong>inlinedImageExcludeList</strong></td>
				<td>
					A comma separated list of image names (may include the '?' and '*' wildcard characters) listing the names of images that should not be inlines.&nbsp; Any images listed here will not be inlined, regardless of whether or not they satisfy any of the other conditions specified about.</td>
			</tr>
		</tbody>
	</table>