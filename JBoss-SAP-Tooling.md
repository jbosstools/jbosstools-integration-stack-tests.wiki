# JBoss SAP Tooling

## Installation

1. Install JBoss Fuse tooling
1. File > Import ... > Install JBoss Fuse SAP Tool Suite
1. Set appropriate SAP libraries

### Warning
The update site for SAP tooling is discovered from http://download.jboss.org/jbosstools/configuration/ide-config.properties. If you want to set the update site manually, follow these steps:

1. Open jbdevstudio.ini (or eclipse.ini)
2. Add system properties 
* -Djboss.discovery.site.integration-stack-sap.url=http://download.jboss.org/jbosstools/updates/integration/mars/integration-stack/fuse-tooling/ (Mars)
* or -Djboss.discovery.site.integration-stack-sap.url=http://download.jboss.org/jbosstools/updates/integration/luna/integration-stack/fuse-tooling/ (Luna)
* -Djboss.discovery.site.integration-stack-sap.feature=org.fusesource.ide.sap.feature.feature.group