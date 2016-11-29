** Description**
Need to give the study stable_id and dataset stable_id, then delete the association in study_dataset_usage table
by
delete from study_dataset_usage where study_id in (select study_id from study where stable_id = 'EGAS') and dataset_id in (select dataset_id from dataset where stable_id = 'EGAD')

Then update the drupal database by
delete from study_dataset where study_id in (select study_id from study where stable_id = 'EGAS') and dataset_id in (select dataset_id from dataset where stable_id = 'EGAD')

