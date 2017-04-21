
**log onto the ega_prod first**
source .mvbashrc

sudo -u ega-prod bash

crontab -l

get into /nfs/ega/private/ega/production/packet_importer and run the program

/nfs/ega/private/ega/production/java/latest/bin/java -jar /nfs/ega/private/ega/production/packet_importer/packet_importer.jar  config prod dataset_stable_id

if there is an error message please check the packet table desc order by the stable_id. Then check the stable_id_sequence table, make sure the current_number is the same as the top 1 row's stable_id

----------------------------
check the number of records by
SELECT

r.ega_id,
rx.filename
FROM
RUN r,
XMLTABLE(
'/RUN_SET/RUN/DATA_BLOCK/FILES/FILE' PASSING r.RUN_XML COLUMNS filename VARCHAR2 (512) PATH '//@filename'
) rx,RUN_EGA_DATASET red
WHERE
r.ega_id IS NOT NULL
and red.ega_dataset_id='EGAD00001003131'
and red.run_id=r.run_id;
UNION

SELECT
a.ega_id,
ax.filename
FROM
ANALYSIS a,
XMLTABLE(
'/ANALYSIS_SET/ANALYSIS/FILES/FILE' PASSING a.ANALYSIS_XML COLUMNS filename VARCHAR2 (512) PATH '//@filename'
) ax,ANALYSIS_EGA_DATASET aed
WHERE
a.ega_id IS NOT NULL
and aed.ega_dataset_id='EGAD00001003131'
and aed.analysis_id=a.analysis_id;

is the query to check ERAPRO for dataset file contents. 

select
audit_file.file_name
FROM
audit_file
JOIN packet_audit_file_linker
ON audit_file.file_id = packet_audit_file_linker.file_id 
JOIN packet
ON packet_audit_file_linker.packet_stable_id = packet.stable_id 
JOIN dataset
ON packet.dataset_id = dataset.dataset_id
WHERE
dataset.stable_id=‘EGAD00001003131’
is to check the audit database. 

save the erapro.csv and audit.csv and then run the code
/nfs/ega/private/ega/work/ivy/code/comparePacket_loading.pl

print out the stable_id in erapro but not in audit.