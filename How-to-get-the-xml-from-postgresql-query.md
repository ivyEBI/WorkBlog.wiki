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



here is an example from the era.sample - sample_xml
"SYS"."XMLTYPE"('<?xml version="1.0" encoding="UTF-8"?>
<SAMPLE_SET>
 <SAMPLE alias="NAPG1592559-sc-2011-04-13T17:50:49Z-980699" accession="ERS029217" center_name="SC" broker_name="EGA">
   <IDENTIFIERS>
     <PRIMARY_ID>ERS029217</PRIMARY_ID>
     <SUBMITTER_ID namespace="SC">NAPG1592559-sc-2011-04-13T17:50:49Z-980699</SUBMITTER_ID>
   </IDENTIFIERS>
   <SAMPLE_NAME>
     <COMMON_NAME>human</COMMON_NAME>
     <TAXON_ID>9606</TAXON_ID>
     <SCIENTIFIC_NAME>Homo sapiens</SCIENTIFIC_NAME>
   </SAMPLE_NAME>
   <SAMPLE_ATTRIBUTES>
     <SAMPLE_ATTRIBUTE>
       <TAG>Strain</TAG>
       <VALUE/>
     </SAMPLE_ATTRIBUTE>
     <SAMPLE_ATTRIBUTE>
       <TAG>Sample Description</TAG>
       <VALUE/>
     </SAMPLE_ATTRIBUTE>
     <SAMPLE_ATTRIBUTE>
       <TAG>ArrayExpress-Sex</TAG>
       <VALUE>female</VALUE>
     </SAMPLE_ATTRIBUTE>
     <SAMPLE_ATTRIBUTE>
       <TAG>ArrayExpress-Species</TAG>
       <VALUE>Homo sapiens</VALUE>
     </SAMPLE_ATTRIBUTE>
   </SAMPLE_ATTRIBUTES>
 </SAMPLE>
</SAMPLE_SET>
')