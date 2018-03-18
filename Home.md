# Quickstart

1. get your self a universAAL distro.
   1. Download any of the ready built [releases](https://github.com/universAAL/distro.karaf/releases) and uncompress
   2. You may [build from source](Build_from_source)
2. run `bin/karaf` (use the appropriate script according to your Operative System) 
4. this will start universAAL middleware by default (in versions up to 3.4.0 you'll need to run `feature:install uAAL-MW`). To add specific components use the command `feature:install <name_of_component>`, you may find the full list of components by running the command `feature:list | grep universAAL` (please find the documentation about the functions each provide and how to configure each on our wikis)
   1. features will automatically install dependencies, i.e. if you choose an ontology feature, it will install all universAAL and all needed ontologies before it.
   2. "uAAL-Basic.Coordinator" feature (`feature:install uAAL-Basic.Coordinator`) is the recommended core for typical basic runs.
5. To deploy your own apps there are different methods
   1. you may add your modules (a.k.a. bundles) to the _deploy_ folder. Every jar file placed in this folder is automatically installed, and uninstalled if it is removed. This is only recommended for tests - the start order is not reliable.
   2. Manually install the bundle, using the command `install`. For bundles compiled with Maven this is like `install mvn:groupId/artifactId/version` (add ''wrap:'' before ''mvn:'' if it's a jar library rather than a OSGi bundle).
   3. create [your own karaf features](Creating-a-new-feature-for-your-application), copy the _feature.xml_ file to _deploy_ folder or [configure your Karaf container](Creating-a-new-feature-for-your-application#using-a-karaf-feature-in-universaal-distributions).
6. [Debugging](Debuging-with-karaf), the Karaf distro is already set up to be debug-able. To debug from Eclipse, create a new debug configuration from Run > Debug Configurations > Remote Java Application > New. Name the newly created config and edit its Connection Properties to host: localhost, and port: 5005. Once the Karaf distro is running, select this debug configuration from Eclipse and click Debug. Any breakpoint you set in your code or in uAAL source code will interrupt like debugging as usual.

## Video tutorial
[![Using Karaf to run universAAL IoT](https://img.youtube.com/vi/kXyEz2EyLAM/0.jpg)](https://www.youtube.com/watch?v=kXyEz2EyLAM)

## Quick Notes
To reset the container: delete the _data_ folder; alternativelly add `clean` to the launching command (which just deletes the _data_ folder automatically)

Karaf can be runned as background service by using the `start` and `stop` scripts instead of the `karaf` script. To access command line to background karaf service launch the `client` script.
To set up karaf as a system daemon, try using the [service wrapper](https://karaf.apache.org/manual/latest/#_service_wrapper) feature.

In embedded systems, using the JVM's distribution for ARM architecture (like the Raspberry Pi) for example, the standard karaf script may fail. The _server_ flag is not recognized, the solution [is simple](http://icodebythesea.blogspot.com.br/2013/04/adventure-time-apache-karaf-on.html): edit _bin/karaf_ and remove the server tag.

# Further Details
* [Step-by-Step Guide](Running-universAAL-in-Karaf)
* [Running the Lightning Example](Lightning-example)
* Features
   * [universAAL core Features](Karaf-features-in-universAAL)
   * [Step-by-step creating custom feature](Creating-a-new-feature-for-your-application)
* [Debugging](Debuging-with-karaf)
* [Useful karaf commands](Karaf-Commands)
* [System Properites, and other general configurations for universAAL](General-configuration)
* [Docker File](Docker)
* [Trouble shooting](FAQ)
