1 Create a folder under the local machine
  clone the archivePipeline from git hub 
  clone the archiveCommonLib from git hub

2 Copy the set.xml from /nfs/ega/private/ega/test_production/set.xml to your local machine

3 Delete the last profiler in the set.xml and copy it to .m2 folder change the name from set.xml to setting.xml

4 mvn clean install -P ega-pipeline, Run it under archiveCommonsLib folder

5 mvn clean install -DskipTests -P ega-pipeline, Run it under archiveCommonsLib folder

6 can do mvn clean install -DskipTests -P ega-pipeline-dev instead of -P ega-pipeline

Then can change the code and play around