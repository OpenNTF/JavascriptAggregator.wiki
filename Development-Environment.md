We primarily use [eclipse](http://www.eclipse.org)(Indigo) when developing this project.  We use [maven](http://maven.apache.org/guides/getting-started/index.html) to build it with the [m2e](http://eclipse.org/m2e) and [egit](http://www.eclipse.org/egit) plugins in eclipse.

The project root consists of 3 child maven projects:
 1. **jaggr-service** - The aggregator.
 2. **jaggr-sample** - A sample application that uses the aggregator.
 3. **jaggr-sample-dojo** - A sample bundle that provides dojo (currently 1.8) for the sample webapp.

Once all of the maven projects are imported into your workspace, you should build the parent project at least once (which will build the children projects and provide you with osgi bundles that you can deploy to a server to test)

You can build any of the projects by right clicking on it and choosing:
**Run As -> Maven build**

## Getting the source code
*Note: These instructions may vary slightly over time.*
 1. Ensure that you've installed [egit](http://www.eclipse.org/egit) and [jgit](http://www.jgit.org) too if you don't have git installed on your machine.  
You will also need to install [m2e](http://eclipse.org/m2e).  We've had the best luck installing at least version 1.2 from [the repository listed on the m2e site](http://eclipse.org/m2e/download).
 2. Create a fork of this project and obtain the url for your fork (standard GitHub stuff)
 3. Right click -> Import...  
![Import](//raw.github.com/wiki/ddumontatibm/JavascriptAggregator/Development-Environment.images/import.png)
 4. Choose **Git -> Projects from Git**, **Next**, then **URI**
 5. Fill in the info from step 2 and click **Next**  
![git](//raw.github.com/wiki/ddumontatibm/JavascriptAggregator/Development-Environment.images/git.png)
 6. Chose the options that suit you on the next few screens
 7. When you get to the project import screen, choose to import the existing project  
![gitwizard](//raw.github.com/wiki/ddumontatibm/JavascriptAggregator/Development-Environment.images/gitwizard.png)
 8. Select the **jaggr** project and choose finish. You should now have the jaggr project in your workspace.
 9. Right click on the jaggr project and choose **Import...** then **Maven -> Existing Maven Projects** 
 10. Select the **jaggr-service**, **jaggr-sample**, and **jaggr-sample-dojo** projects and click finish.

 ## Building the source code (under construction)
  1. 