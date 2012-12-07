> For using the discovery by browsing, see: [Setting up the discovery by browsing tool](https://github.com/easysoa/EasySOA/wiki/Setting-up-the-discovery-by-browsing-tool), 
[Discovery by Browsing introduction](https://github.com/easysoa/EasySOA/wiki/Discovery-by-Browsing)

## How to update node libraries

* Go to `easysoa-discovery-browsing/js`
* Run `npm update`
* Before to commit the files, you'll need to temporarily disable the *.gitignore* `bin/` line (comment it with *#*), since some modules contain a bin folder that must be committed.
* Commit the contents of `easysoa-discovery-browsing/js`
* Cancel the change to the *.gitignore*

## Discovery by browsing enrichment

> TODO