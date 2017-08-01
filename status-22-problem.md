There are some files, stuck at status 22. 

1 Check the audit database.
select * from audit_file where archive_status_id = 22;

2 Check its previous status using /nfs/ega/private/ega/production/java/latest/bin/java -jar Status22Check-1.0-SNAPSHOT-jar-with-dependencies.jar  -con configJA5.properties

3 if the previous status is 3 and there is no status =28 then which means the user has to upload the file again. 
 use the cleversafe to double check it again (there is a script to do that);Check whether it is archived md5 is equals to the internal md5. check the profiler database, and then check the ega box.

https://www.ebi.ac.uk/seqdb/confluence/display/EGA/Working+with+Cleversafe
if the file is there, then use tmp_stage_3.pl

4 if the previous status is 14. check using the  tmp_stage_3.pl to change the status id
perl tmp_stage_3.pl EGAF00001701959  `cat /nfs/ega/private/ega/work/saif/CVS_LOCAL/ega-configurations/keys/CGP_internal`