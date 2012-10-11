## Building EasySOA V1

* [Download](https://maven-eu.nuxeo.org/nexus/content/repositories/public-releases/org/nuxeo/ecm/distribution/nuxeo-distribution-tomcat/5.5.0-HF15/nuxeo-distribution-tomcat-5.5.0-HF15-nuxeo-cap.zip) and install Nuxeo DM 5.5 (Tomcat)
* Clone the sources (`git clone git://github.com/easysoa/EasySOA-Incubation.git`)
* From the repository root, run `mvn clean install`
* As we're still early in development, there's no real solution (yet) for deploying the Nuxeo bundles and their libs. Here is a Shell snippet to copy the dependencies from your Maven repository:

```
EASYSOA_NUXEO_ROOT=$HOME/bin/nuxeo-cap-5.5-tomcat/
cd ~/.m2/repository/net/sf/jung
cp ./jung-algorithms/2.0.1/jung-algorithms-2.0.1.jar $EASYSOA_NUXEO_ROOT/lib
cp ./jung-graph-impl/2.0.1/jung-graph-impl-2.0.1.jar $EASYSOA_NUXEO_ROOT/lib
cp ./jung-api/2.0.1/jung-api-2.0.1.jar $EASYSOA_NUXEO_ROOT/lib
cd ~/.m2/repository/net/sourceforge/collections
cp ./collections-generic/4.01/collections-generic-4.01.jar $EASYSOA_NUXEO_ROOT/lib 
unset EASYSOA_NUXEO_ROOT
```

* To deploy the bundles, you can use the `easysoa-registry-v1/nuxeo.rb` Ruby script. Open it and change the *NUXEO_PATH* constant, then run `./nuxeo.rb deploy` to deploy the bundles.
* Run Nuxeo, if everything worked the login screen should be customized to the EasySOA branding.