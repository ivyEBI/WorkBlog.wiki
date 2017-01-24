Task Description:
Select all files from Audit_file (in the audit database) where status is 28 or 58 and file_name ends with ".gpg"
Use ReS (via the ReS client code in Java) to place a reencrypted file in the staging area.
At this point we will need a new set of tables to monitor this process. This could be something similar to audit_file.
The process from this point will involve providing an entry in the Profiler database instructing FIRE to archive the file.
This process should then be monitored using the 'archive' table in profiler.
When the archive_location_id =2 (archived), the file should be marked as 're encrypted and deleted from staging. This marking should happen in the new tables only.
If you can set this process up for one file using the current key then the actual key strategy can be worked out after the successful re-encrypting and archiving of test files.
Any questions can be answered by me or Pablo.
After the reencrption, save the information in ega_archive database (archive, file tables)
**The profiler database**
jdbc:mysql://mysql-var-ega-pro-filer-prod:4320/ega_ARCHIVE
-uivyding -pivyding
user:ivyding password:ivyding