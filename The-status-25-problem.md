1 profiler.archive_location_id = 2 (means the file is archived), fire_exit_reason is "File doesn't exit in staging area", which means the file was tried to be archived twice, and he second time, the file was already archived. 

2 delete the fire_exit_reason

3 set file status to 14

4 it should go to 28 automatically.


ps /nfs/ega/private/ega/test_production/Archive_pipeline/stage1/pipelineLog.sh file_stable_id is to check the logs