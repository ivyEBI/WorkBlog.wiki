test:
select sdu.* from study_dataset_usage sdu, dataset d, study s 
where sdu.study_id = s.study_id and sdu.dataset_id = d.dataset_id
and d.stable_id = '' and s.stable_id = '';

if there is no record
then 
select study_id from study where stable_id = '';
select dataset_id from dataset where dataset_id = '';
insert into study_dataset_usage(study_id,dataset_id,usage_type_id,created) VALUES
(3571,5789,1,'2017-09-06 10:25:00');