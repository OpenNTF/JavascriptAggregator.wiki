This feature is new in version 1.2

The Aggregator uses various encoding techniques to minimize the space needed to specify modules and features in request URLs in order to minimize request splitting.  Unfortunately, this makes the URLs indecipherable to a human observer.  Sometimes, it is useful to know which modules the Aggregator is asking for, or which features are defined, in a request URL.

For this purpose, the Aggregator provides the `combo/dojo/requestDecoder` module.  The module can be loaded after the application has been loaded by entering the require statement to load the module in the JavaScript debugger console.  For example:

```require(['combo/dojo/requestDecoder'], function(decoder){window.requestDecoder=decoder;})```

Once the decoder module is loaded, you can invoke the decoder's `decode` method, specifying the aggregator URL you want to decode.

```requestDecoder.decode('<paste URL here>');``` 

The decoder returns a property map specifying the modules and features contained in the request. 