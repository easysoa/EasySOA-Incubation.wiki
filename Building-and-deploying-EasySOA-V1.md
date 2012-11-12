## Building EasySOA V1

* [Download](https://maven-eu.nuxeo.org/nexus/content/repositories/public-releases/org/nuxeo/ecm/distribution/nuxeo-distribution-tomcat/5.5.0-HF15/nuxeo-distribution-tomcat-5.5.0-HF15-nuxeo-cap.zip) and install Nuxeo DM 5.5 (Tomcat)
* Clone the sources (`git clone git://github.com/easysoa/EasySOA-Incubation.git`)
* [Configure your access to the Nuxeo Studio repository](Configuring the Nuxeo Studio repository settings)
* From the repository root, run `mvn clean install`
* The libaries/bundles are packaged in `./easysoa-registry-v1/easysoa-registry-packaging/target`.

## Deploying EasySOA V1

**Manually**

* Copy the contents of `./easysoa-registry-v1/easysoa-registry-packaging/target` to the root of your Nuxeo DM 5.5 distribution.

*or*

**Through scripts**

* To deploy the bundles, you can use the `easysoa-registry-v1/nuxeo.rb` Ruby script. Open it and change the *NUXEO_PATH* constant, then run `./nuxeo.rb deploy` to deploy the bundles*. 
* Run Nuxeo, if everything worked the login screen should be customized to the EasySOA branding.

*There is also a few other commands like `./nuxeo.rb build` or `./nuxeo.rb reset` that can help.