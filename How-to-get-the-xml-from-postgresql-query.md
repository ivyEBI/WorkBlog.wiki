The example is for run
SELECT
   
   r.ega_id,
       rx.xml_filename,
       r.STATUS_ID
FROM
   RUN r,
    xmltable('/RUN_SET/RUN/DATA_BLOCK/FILES/FILE'
   PASSING r.run_xml
   COLUMNS
     xml_filename varchar2(512) PATH '//@filename',
     xml_md5 varchar2(512) PATH '//@unencrypted_checksum'
 ) rx, RUN_EGA_DATASET red
WHERE
   r.ega_id IS NOT NULL
and red.ega_dataset_id='EGAD00001001337'
and red.run_id=r.run_id;