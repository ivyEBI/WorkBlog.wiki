1 use the egatst database

2 create table complicated_phenotype as 
select distinct val from vw_sample_attributes where (tag='phenotype' or tag='Phenotype') 
and val != 'unknown' and val!='Unknown' 
and (val like '%HP%' or val like '%Orphanet%' or val like '%EFO%') 
and (val like '%;%' or val like '%,%') and val not like '%(EFO%'; 
select * from zooma_output where  ontology_term like 'HP%' order by property_val;

2.0 select unnest(regexp_split_to_array(val, ';|,')) as split_val from complicated_phenotype;

2.1 save the result as complicated_phenotype.txt

2.2 grep ':/_' complicated_phenotype.txt > complicated_phenotype_modified.txt

2.3 sort complicated_phenotype_modified.txt | uniq > complicated_phenotype_modified1.txt

2.4 nano complicated_phenotype_modified1.txt to modify the space and column name

3 select distinct val from vw_sample_attributes where (tag='phenotype' or tag='Phenotype') and val != 'unknown' and val!='Unknown' and val not in (select val from complicated_phenotype)

3.1 save the result as normal_phenotype.txt

3.2 manually modify the file

3.3 cat complicated_phenotype_modified1.txt . normal_phenotype.txt > all_phenotype.txt

4 use excel to add second column phenotype

5 map to zooma select EFO, HP, Orpha and generate 2 files. (no type, phenotype)

6 Create a table
create table zooma_without_phenotype(
property_type text,
property_val text,
ontology_term_vabel text,
ontology_term_synonym text,
confidence text,
ontology_term text,
ontology text,
sources text,
study text);

and zooma_with_phenotype

6 load the file into the table

8 there is a problem - some sample's phenotype attributes are mapped to more than one ontology term.