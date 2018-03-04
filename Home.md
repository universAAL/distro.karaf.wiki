# Quickstart

1. get your self a universAAL distro.
   1. Download any of the ready built [releases](https://github.com/universAAL/distro.karaf/releases) and uncompress
   2. You may [build from source](Build_from_source)
2. run `bin/karaf` (use the appropriate script according to your Operative System) 
4. this will start universAAL middleware by default. To add specific components use the command `feature:install <name_of_component>`, you may find the full list of components by running the command `feature:list | grep universAAL` (please find the documentation about the functions each provide and how to configure each on our wikis)
5. you may add your modules (a.k.a. bundles) to the _deploy_ folder, this will automatically launch them. As an alternative you can create your own [karaf features](https://karaf.apache.org/manual/latest/provisioning)

## Quick Notes
To reset the container: delete the _data_ folder; alternativelly add `clean` to the launching command (which just deletes the _data_ folder automatically)

Karaf can be runned as background service by using the `start` and `stop` scripts instead of the `karaf` script. To access command line to background karaf service launch the `client` script.

# Further Details
* [Step-by-Step Guide](Running-universAAL-in-Karaf)
* [Running the Lightning Example](Lightning-example)
* Features
   * [universAAL core Features](Karaf-features-in-universAAL)
   * [Quick guide to create your own features](Quick-start-guide-in-Karaf-features)
   * [Step-by-step creating custom feature](Creating-a-new-feature-for-your-application)
* [Some tips when developing with karaf](Developing-in-Karaf-tips)
* [System Properites, and other general configurations for universAAL](General-configuration)
* Useful karaf commands (Comming soon)
* Docker File (Comming soon)