The SQL generating the sample_map has been changed to allow for the presence or not of a leading '/':
SELECT sm.sample_alias,sm.sample_id,sm.sample_map_filename,fa.ega_file_id,sm.dataset_id FROM ega.ega_sample_map SM 
JOIN era.EGA_SUBMISSION_FILE_ARCHIVED FA ON (SM.FILE_NAME=FA.FILE_NAME OR SM.unenc_FILENAME=FA.FILE_NAME 
OR regexp_replace(SM.FILE_NAME,'/','')=FA.FILE_NAME OR regexp_replace(SM.unenc_FILENAME,'/','')=FA.FILE_NAME)
WHERE dataset_id=?
Jeff Almeida-King we should document all possibilities where the filename given either in the XML, or via Webin can differ from the filename in EGA_SUBMISSION_FILE and ensure that EGA_SUBMISSION_FILE has the same filename as that referenced by the ANALYSIS / RUN : ticket https://www.ebi.ac.uk/ena/jira/browse/EE-294 to be assigned in a suitable sprint