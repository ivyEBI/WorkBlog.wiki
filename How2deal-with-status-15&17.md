There are some files stuck at stage 15&17. I have to push them manually

The email from pablo
- Stage 0 (submitted file md5 check): takes file in status 1, if the encrypted md5 is good, they go to 17.

- Stage 1 (reencryption): takes a file in status 17, reencrypt it, and if everything goes well, the file goes to 14.

So, the correct action for the status 15 and 17 files was:

- Status 15 files to 1: status 15 means "error in reencryption", so there is no need to run stage 0 again (the submitter md5 was already verified). The manual solution would be push the files to 17, not to 1. But pushing them to 1 at the end is going to work, just will take more time. I have updated https://www.ebi.ac.uk/seqdb/confluence/display/EGA/Status+codes+used+in+Archive+Pipeline to include this in the status 15 "action if stalled". Also, there is a cron that push back daily the files in status 15: if there are files in status 15 in the monitor email, you need to check if the cron is working.

- Status 17 files to 4: this is not going to work directly. Status 17 means "Submitted md5 OK". This is a wait status, there is a cron that every minute looks for file in 17 and submit jobs to process those files in LSF. Every file submitted to LSF by this cron is updated to 4 (that means Queued in LSF). If you push a file to 4, the cron is not going to submit a job for it, and it will be there forever. For dealing with dead jobs in LSF, there is a cron that rescue daily the files in status 4 that are not in the LSF queue. If you see status 4 files in the monitor emails, it means that the cron is not working and you have to review it. You may be asking, "if there is a cron that takes every minute the files in status 17, why there are files that are more that one minute in status 17, sometimes hours?" Well, the LSF queue is not infinite, so we limit the number of Stage 1 jobs running at the sime to 100. So, if there are 500 files in status 17, 100 will go to LSF (and status 4), the other 400 will be waiting in 17. Then the jobs will be finishing and new files will be moving from 17 to 4, until there is no files in status 17.

I see a problem now in audit_file: there are a lot of files in status 4 (probably the ones you pushed from 17 to 4). This can be a sign that the cron that "rescue" the files in status 4 is not working. Please look for that cron in the pg-vault-001 crontab (for user ega-prod) and investigate why is not working. 
