**Description**

The Drupal, Audit database should have the same data as ERAPRO. Once there is a ticket to change the contact detail for Drupal and Audit database, JA5 project can be used to update these two databases automatically.

Once a stable_id is given(EGAC000**), JA5 can get its corresponding xml file and meanwhile get its corresponding data from the Audit, Drupal database, compare these data, if there is any difference, update the database. 

**Code**

* The github directory     /users/ivyding/EGA/MetaData/JA5 - have to delete the config file before push to github
* The local directory      /users/ivyding/IdeaProjects/JA5 - with config file at src/main/resource/
* Run the code

  java -jar JA5-1.0-jar-with-dependencies.jar \<config file\>, \<stable_id\>,mode,"contact", \<\<xml directory\>\>
  xml directory is optional, as the config file have this parameter as well
  mode=1 means will change Audit, Drupal, mode=2 means can only change Drupal

* The Xml.Object class, is to parser the xml file into object. Currently the Xml.Object cannot deal with list of 
  object. eg \<Data_set\>
                 \<contact\>\</contact\>
                 \<contact\>\</contact\>
             \</Data_set\>

* The UnzipXml class is to unzip xml.gz file

* The xml file is at /nfs/ega/public/box/meta_info/EGA

* after updating, please check the website https://www.ebi.ac.uk/ega/dacs/EGAC00001000541



