1 Check the select * from audit_archive_process_log where stable_id = 'EGAF00001670592' order by TIMESTAMP; at the audit database.

2 If the previous status is 4, check the lsf job list, if there is no job running or pending, then change status to 1 and meanwhile have to check the profiler database