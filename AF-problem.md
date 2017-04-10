1 mysqldump the audit table access_domain, audit_attribute_CV, audit_file, audit_sample, audit_sample_attribute, dac, dataset, dataset_type, packet, samples, stable_id_sequence, study, study_dataset_usage, submission to ivy_test database. 

2 use the config file under /nfs/ega/private/ega/work/ivy/code/config

3 source /nfs/ega/private/ega/production/CVS/ega-configurations/.production_bashrc

4 perl AF_parse.pl -i /nfs/ega/public/box/ega-box-79/AF_dropbox/EGAS00001002324.xlsx 

5 java -Xmx20G  -jar af_step2.jar config jdbc:mysql://pg-mysql-vault-ega-prod:4189/af_stage_EGAS00001000815  prod 

6 after that check the sample numbers for the study