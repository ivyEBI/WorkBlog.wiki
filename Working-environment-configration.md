**The latest version of Java** /nfs/ega/private/ega/production/java/latest/bin/java
**MetaMonit** : http://pg-ega-pro-10.ebi.ac.uk:8104/status/hosts/

**ERAPRO XML files location** : /nfs/ega/public/box/meta_info/EGA/

**How to use latest java on server**: /nfs/ega/private/ega/production/java/latest/bin/java

**The Audit database**
                         - Check the /nfs/ega/private/ega/work/ivy/code/JA5/src/main/resources/configJA5.properties

**The Drupal dataset**

**The postgresql dataset** -Check the  /nfs/ega/private/ega/work/config/.databases

**The Systems wiki**
http://systems.ebi.ac.uk

**EGA Confluence**
https://www.ebi.ac.uk/seqdb/confluence/display/EGA/EGA+Home (EGA home)
https://www.ebi.ac.uk/seqdb/confluence/display/EGA/EBI+EGA+Technical+documentation (main EGA technical endpoint)

https://www.ebi.ac.uk/seqdb/confluence/display/EGA/Java+Archive+Pipeline+Stage+1 (Pipeline Stage 1 doc)
https://www.ebi.ac.uk/seqdb/confluence/display/EGA/Status+codes+used+in+Archive+Pipeline (Meaning of every pipeline status code)

** EGA Private Github**
https://github.com/EbiEga/archivePipeline (pipeline code)

https://github.com/EbiEga/archiveCommonsLib (Java library used by the pipeline, include classes for connection to audit and profiler databases)

https://github.com/EbiEga/reencryptionServiceClient (RES Client: Java wrapper for RES service REST API. Used by the pipeline to re-encrypt the files)

**Maven private repositories:**
http://172.22.70.53:8081/nexus (Variation team Maven private repository. it should be in http://variation-devtools:8081/nexus, but the name is not being resolved now so I pointed the IP address)

http://ena-dev:8081/artifactory/webapp/ (ENA maven private repository)

**Compile the whole package:**
mvn clean package

**Programming Skill**
https://en.wikipedia.org/wiki/SOLID

**PEA database**
/nfs/ega/private/ega/production/HELPDESK_UTILS/config ---- the last one

**The ERAPRO database**
port 1541, host ora-vm-009.ebi.ac.uk, connection name is ERAPROP, password is changeme

**Update mysql database with commit**
SET autocommit = 0;

START TRANSACTION;
  UPDATE ...;
COMMIT