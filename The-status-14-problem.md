once the ega-monitor emailed the status 14 files, check it in the audit_file table in the audit database, and then check them in the profiler database (file,archive tables), if no record in the profiler database, then please do the following steps.

****If there are many files in status = 14
 1 Check if the cron for stage 3 is disabled
 2 If the cron is enabled, check if there is a 'dead' job for stage 3 in the LSF (a job that has been in the cluster for long but is really not doing anything). Until this job finish, a new job for stage 3 wont be launched.
 3 if the cron is enabled and there is no dead job, stage 3 is working well. Now please follow the following steps.

------------
That file in status 14 has a record in the profiler "file" table but the one in the "archive" table is not there:

SELECT * FROM archive WHERE name LIKE '%PV934_BMMNC_CHX.bam.cip' -> returns one row, with fileId 1424979

SELECT * FROM file WHERE file_id = 1424979 -> no rows returned

I have checked the md5 for the file in the archive, and it is not the same that the md5 in audit. So we have to run the pipeline again, and the overwrite the file in the archive. Steps to do:

1. Remove file from the profiler. Execute those commands:

cd /nfs/ega/private/ega/test_production/Archive_pipeline/pipelineUtils/cleanProfilerData/

python removeProfilerData.py EGAF00001577876

You should see some messages telling it has found one row in the archive table, none in the file table, and that it has deleted the row in the file table, and finally that the file has been pushed to 17.

2. Now the file will be reencrypted and will go to status 14. The file is 11 Gbs so it will be reencrypting 10 to 15 minutes.

3. Fire will return an "File already in archive Error", and the stage 3 will move the file to status 24 (is a new status is still not documented, but that means that, that there is one file with the same name in FIRE).

4. Go to the profiler database, look the file in the "archive" table and set "archive_action_id" to 3 (means replace file), fire_action_id to NULL, fire_exit_code to NULL (or empty or 0 if NULL is not valid) and fire_exit_reason to NULL. FIRE will create a new job. If you refresh the row in the archive table will see that a new fire_action_id has been added. When FIRE finish, will update (hopefully) the archive_location_id value to 2, and the fire_exit_code to 0.

5. Update the file in audit_file manually to 14. Then stage 3 will verify the md5 and the file will go to 28 (wait a couple of minutes for that). 