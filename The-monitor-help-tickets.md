get onto the crontab screen, use the pg-vault-003 
/nfs/ega/private/ega/work/dylan.monitor_emails.pl

        status code
stage 1： 0-17

stage 2： 17-14

stage 3： 14-22

stage 4： 22-18

In pg-vault-003 crontab /nfs/ega/private/ega/work/dylan/monitor_emails.pl

Description of pipeline status: https://www.ebi.ac.uk/seqdb/confluence/display/EGA/Status+codes+used+in+Archive+Pipeline
X are stuck
Many files in 14
-> FIRE is not working -> Check if FIRE is actually working and create a sysinf ticket if not

Look for one of the older status 14 files (file_updated) in the profiler archive table:

SELECT * FROM archive WHERE file_id IN (SELECT
    file_id
FROM
    file
WHERE
    ega_file_stable_id IN(
        'EGAF00001566787'
    )
)

Look at the last 5 columns:
- archive_action_id: 1 means 'archive file'
- archive_location_id: 2 means the file is in Cleversafe (is archived), 1 means is not archived
- fire_action_id : FIRE job id (useful for telling systems which files are not being archived).
- fire_exit_code: NULL (The FIRE job has not finished) or one number code (systems knows what they means)
- fire_exit_reason: NULL (the FIRE job has not finished) or a message describing the error FIRE has encountered.

So, archive_action_id =1, archive_location_id =1, a fire_action_id but not fire_exit_code and fire_exit_reson means FIRE is not working. -> WRITE sysinf

Files in 4 or 34

LSF jobs (for pipeline stage 1) have died without finishing (34 means "stage 1 RUNNING"). Execute this script:

/nfs/ega/private/ega/test_production/Archive_pipeline/stage1/rescueStatus34And4Files.sh -> Now in the crontab
Files in 16 or 35

LSF jobs (for pipeline stage 1) have died without finishing (35 means "stage 0 RUNNING"). Execute this script:

/nfs/ega/private/ega/test_production/Archive_pipeline/stage0/rescueStatus35And16Files.sh -> Now in the crontab


Vault disk usage

If it goes over 80%, check if the pipeline is working well. 
----------
Have to check the ega-monitor email everyday morning. 
* log onto the profiler database
* select * from audit_file where archive_status_id = 14 order by file_updated asc
* Then run the stage3 program by crontab (New Archive pipeline)
