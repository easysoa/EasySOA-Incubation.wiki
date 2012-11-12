Use this as an example to update your **~/.m2/settings.xml** configuration. You'll need to have a [Nuxeo Studio](http://www.nuxeo.com/fr/produits/studio) account. (TODO: Alternate build solution that doesn't require to have a such account)

```
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0
                      http://maven.apache.org/xsd/settings-1.0.0.xsd">
    
  <servers>
    <server>
      <id>nuxeo-studio</id>
      <username>NXSTUDIO-USERNAME</username>
      <password>NXSTUDIO-PASSWORD</password>
    </server>
  </servers>
  
</settings>
```