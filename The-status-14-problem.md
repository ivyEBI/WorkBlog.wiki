Get monitor email - * files stuck in status 14

1 If there are lots of files in 14
1a check the stage 3 job is disabled in crontab.
1b If the cron is enabled, check if there is a 'dead' job for stage 3 in the LSF (a job that has been in the cluster for long but is really not doing anything). Until this job finish, a new job for stage 3 wont be launched.

2 If the file size is too big

3 If 1,2 cannot solve the problem, please check audit.audit_file, profiler.file, profiler.archive, and archive_action_id = 1, archive_location_id = 1, fire_action_id is not null, fire_exit_code is null, fire_exit_reason is null; check the file size, (1) may be it is too big and need more time to process. (2) FIRE has problem.

4 If 1,2 cannot solve the problem, and there is no record in profiler.file.
eg.
SELECT * FROM archive WHERE name LIKE '%PV934_BMMNC_CHX.bam.cip' -> returns one row, with fileId 1424979

SELECT * FROM file WHERE file_id = 1424979 -> no rows returned

AND

the md5 for the file in the archive is not the same that the md5 in audit. So we have to run the pipeline again, and the overwrite the file in the archive. Steps to do:

4a Remove file from the profiler. Execute those commands:

cd /nfs/ega/private/ega/test_production/Archive_pipeline/pipelineUtils/cleanProfilerData/

python removeProfilerData.py EGAF00001577876

You should see some messages telling it has found one row in the archive table, none in the file table, and that it has deleted the row in the file table, and finally that the file has been pushed to 17.

4b Now the file will be reencrypted and will go to status 14. The file is 11 Gbs so it will be reencrypting 10 to 15 minutes.

4c Fire will return an "File already in archive Error", and the stage 3 will move the file to status 24 (is a new status is still not documented, but that means that, that there is one file with the same name in FIRE).

4d Go to the profiler database, look the file in the "archive" table and set "archive_action_id" to 3 (means replace file), fire_action_id to NULL, fire_exit_code to NULL (or empty or 0 if NULL is not valid) and fire_exit_reason to NULL. FIRE will create a new job. If you refresh the row in the archive table will see that a new fire_action_id has been added. When FIRE finish, will update (hopefully) the archive_location_id value to 2, and the fire_exit_code to 0.

4e Update the file in audit_file manually to 14. Then stage 3 will verify the md5 and the file will go to 28 (wait a couple of minutes for that). 


****How to check the LSF jobs
log onto the erapro

bjobs -w

---------
checked the files before 20/12/2017