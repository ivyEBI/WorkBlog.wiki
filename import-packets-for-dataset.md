
**log onto the ega_prod first**
source .mvbashrc
sudo -u ega-prod bash
crontab -l

/nfs/ega/private/ega/production/java/latest/bin/java -jar /nfs/ega/private/ega/production/packet_importer/packet_importer.jar  config prod dataset_stable_id