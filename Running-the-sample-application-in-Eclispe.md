1. Complete the steps outlined in [Development Environment](Development-Environment) to set up your
 Eclipse workspace.
 
2. Select Run->Run Configurations...
3. Select OSGi Framework in the Navigator then click on New
3. Enter JAGGR Sample in the Name field
4. Select Equinox for the Framework
5. Select Workspace and de-select Target Plaform
6. Expand Target Platform and select org.eclipse.equinox.http.jetty
7. Click Add Required Bundles
![Import](//raw.github.com/wiki/chuckdumont/JavascriptAggregator/Running-the-sample-application-in-Eclipse.images/run-config.png)
8. Click Run

Open a web browser and enter the URL http://localhost/testaggr/res/test.html
To load the application without using the Aggregator, use the URL http://localhost/testaggr/res/test-no-aggr.html

