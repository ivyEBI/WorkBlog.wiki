1 Run this program to deal with the status = 23 files /nfs/ega/private/ega/test_production/Archive_pipeline/pipelineUtils/replaceFilesInArchive/setArchiveActionToReplaceInProfiler.sh

2 If the file is still in status 23, please check the log in profiler and audit. update the profiler to replace and audit to 14 only when FIRE_exit_reason is 'File already in the archive', but the md5 is different (the md5 check will fail)

3 Before changing the profiler, make sure the original file is in the public box. 

4 The file will go to status 28
------------------------------
if the ega file is not in public box, then have to check whether it used to be the status 28