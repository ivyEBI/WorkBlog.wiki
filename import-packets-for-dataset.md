
**log onto the ega_prod first**
source .mvbashrc

sudo -u ega-prod bash

crontab -l

get into /nfs/ega/private/ega/production/packet_importer and run the program

/nfs/ega/private/ega/production/java/latest/bin/java -jar /nfs/ega/private/ega/production/packet_importer/packet_importer.jar  config prod dataset_stable_id

if there is an error message please check the packet table desc order by the stable_id. Then check the stable_id_sequence table, make sure the current_number is the same as the top 1 row's stable_id