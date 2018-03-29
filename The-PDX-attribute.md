The sample_attribute view:

create or replace view egapro.vw_sample_attributes as (
select sample_id, sample_att->>'TAG' as tag, sample_att->>'VALUE' as val from (
select sample_id,case when jsonb_typeof(json_file->'SAMPLE_SET'->'SAMPLE'->'SAMPLE_ATTRIBUTES'->'SAMPLE_ATTRIBUTE')='array' then jsonb_array_elements(json_file->'SAMPLE_SET'->'SAMPLE'->'SAMPLE_ATTRIBUTES'->'SAMPLE_ATTRIBUTE')
else json_file->'SAMPLE_SET'->'SAMPLE'->'SAMPLE_ATTRIBUTES'->'SAMPLE_ATTRIBUTE' end as sample_att from egapro.sample_xml
) a);

Count the phenotypes in the whole of EGA:

select count(phenotype) as num, phenotype from (
select sample_id, sample_att->>'VALUE' as phenotype from (
select sample_id,jsonb_array_elements(json_file->'SAMPLE_SET'->'SAMPLE'->'SAMPLE_ATTRIBUTES'->'SAMPLE_ATTRIBUTE') as sample_att from egapro.sample_xml
where json_file->'SAMPLE_SET'->'SAMPLE'->'SAMPLE_ATTRIBUTES'->'SAMPLE_ATTRIBUTE' @> '[{"TAG":"phenotype"}]'
) a
where sample_att->>'TAG' = 'phenotype') b group by phenotype;


The create commands I ran in the AVC room:


create schema pdx;

create table pdx.analysis_sample as (select a.ega_id as analysis_id,s.ega_id as sample_id from erapro_mirror.analysis a
join erapro_mirror.analysis_sample using(analysis_id)
join erapro_mirror.sample s using(sample_id) where a.ega_id is not null);
create table pdx.run_sample as (select a.ega_id as run_id,s.ega_id as sample_id from erapro_mirror.run a
join erapro_mirror.run_sample using(run_id)
join erapro_mirror.sample s using(sample_id) where a.ega_id is not null);

select count(*) from pdx.run_sample;

create table pdx.run_dataset as (select r.ega_id as run_id, ega_dataset_id as dataset_id from erapro_mirror.run_ega_dataset join erapro_mirror.run r using(run_id));


List all phenotypes and the number of them for all samples submitted prior to 2014:
select val, count(val) as num from egapro.vw_sample_attributes where lower(tag) = 'phenotype'
and sample_id in (select ega_id from erapro_mirror.sample WHERE first_created < DATE '2014-01-01' AND ega_id IS NOT null) group by val;

Link to the postgres page on aggregate functions:

https://www.postgresql.org/docs/9.5/static/functions-aggregate.html

https://stackoverflow.com/questions/43870/how-to-concatenate-strings-of-a-string-field-in-a-postgresql-group-by-query?utm_medium=organic&utm_source=google_rich_qa&utm_campaign=google_rich_qa

json_aggregate functions ( there are views on the database egadev schema egapro which use json_agg ):

CREATE OR REPLACE VIEW egapro.vw_sample_json_runs AS
 SELECT x.sample_id,
    array_to_json(array_agg(x.expes)) AS runs
   FROM ( SELECT z.sample_id,
            row_to_json(expe.*) AS expes
           FROM ( SELECT DISTINCT test_samp_dset_exp_run_file.run_id,
                    test_samp_dset_exp_run_file.experiment_id
                   FROM egapro.test_samp_dset_exp_run_file) expe
             JOIN egapro.test_samp_dset_exp_run_file z USING (run_id)) x
  GROUP BY x.sample_id;


