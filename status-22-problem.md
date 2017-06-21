There are some files, stuck at status 22. 
1 Check the audit database.
select * from audit_file where archive_status_id = 22;

2 pick up one file_stable_id
select * from audit_archive_process_log where stable_id = "EGAF00000108213" order by timestamp;

3 if the previous status is 3 and there is no status =28 then which means the user has to upload the file again. 
 use the cleversafe to double check it again (there is a script to do that);