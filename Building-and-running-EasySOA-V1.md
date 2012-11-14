## The easy way

**Through scripts**

* Clone the sources (`git clone git://github.com/easysoa/EasySOA-Incubation.git`)
* [Configure your access to the Nuxeo Studio repository](Configuring the Nuxeo Studio repository settings)
* Make sure Ruby is installed
* From a command-line console (Linux/Cygwin), browse to `./easysoa-registry-v1` and run:

> ./nuxeo.rb fastbuild deploy run
 
* Run Nuxeo, if everything worked the login screen should be customized to the EasySOA branding.

### Ruby script documentation

Type `./nuxeo.rb` without arguments to get the available commands.

## The manual way

### Building EasySOA V1

* [Download](hhttps://maven-eu.nuxeo.org/nexus/content/repositories/public-releases/org/nuxeo/ecm/distribution/nuxeo-distribution-tomcat/) and install the latest Nuxeo DM 5.7 snapshot (Tomcat)
* Clone the sources (`git clone git://github.com/easysoa/EasySOA-Incubation.git`)
* [Configure your access to the Nuxeo Studio repository](Configuring the Nuxeo Studio repository settings)
* From the repository root, run `mvn clean install`
* The libaries/bundles are packaged in `./easysoa-registry-v1/easysoa-registry-marketplace/target`.

### Deploying EasySOA V1

* Unzip the `nuxeo-distribution-tomcat-*-nuxeo-cap.zip` Nuxeo distribution and launch it
* From the Admin center, go to the Update Center > Local packages tab, and import the `easysoa-registry-marketplace-1.0-SNAPSHOT.zip` package.
Copy the contents of `./easysoa-registry-v1/easysoa-registry-packaging/target` to the root of your Nuxeo DM 5.5 distribution.
