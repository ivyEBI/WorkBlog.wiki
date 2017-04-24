/nfs/ega/private/ega/test_production/Archive_pipeline/pipelineUtils

getFilesInStatus.sh -> returns the stable ids for all the files that are in one status

selectFilesStatus.sh -> For a file containing a list of stable Ids, return the status for those files in audit

updateFileStatus.sh -> For a file containing a list of stable Ids, update the status for those files (you need to provide the new status)

replaceFilesInArchive/setArchiveActionToReplaceInProfiler.sh -> For a file containing a list of stable Ids, set the action to 3 (replace) in the profiler database