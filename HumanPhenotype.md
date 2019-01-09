1 use the egatst database

2 select distinct val from vw_sample_attributes where  val !='Unknown' 

3 save the val into a text file; add 'phenotype' in each row, 
  past to the zooma website. Modify the source to HP, save the file - modified_EGAphenotype_after_zooma.

4 modify the file by
  
4.1 get rid of 'Did not map' grep -v 'Di not map' 
4.2 get the ';' by grep -v ';' filename > filename1 and modify the filename1 ; -> ,  and , -> ;
4.3 combine the files into modified_EGAphenotype_after_zooma_final.txt

5 Create a table
create table zooma_output(
property_type text,
property_val text,
ontology_term_vabel text,
ontology_term_synonym text,
confidence text,
ontology_term text,
ontology text,
sources text,
study text);

6 load the file into the table

7 select count(vsa.sample_id), zo.ontology_term from zooma_output zo, vw_sample_attributes vsa where (vsa.tag = 'phenotype' or vsa.tag = 'Phenotype') and vsa.val = zo.property_val and vsa.val !='unknown' and vsa.val !='Unknown' group by zo,ontology_term;
- get how many samples for each HP node.

8 there is a problem - some sample's phenotype attributes are mapped to more than one ontology term.

9 grep -v 'Endosteal hyperostosis, Worth type\|,Intellectual disability, profound\|CD4-positive, alpha-beta memory T cell\|Cerebellar ataxia, Cayman type\|Female external genitalia in individual with 46,XY karyotype\|endometrial endometrioid adenocarcinoma, variant with squamous differentiation\|CD8-positive, alpha-beta T cell\|central memory CD4-positive, alpha-beta T cell\|effector memory CD4-positive, alpha-beta T cell\|naive thymus-derived CD4-positive, alpha-beta T cell\|CD4-positive, alpha-beta T cell\|Congenital muscular dystrophy, Ullrich type\|Congenital muscular dystrophy, Fukuyama type' Modified_EGAphenotype_after_zooma_final.txt > Modified_EGAphenotype_after_zooma_part2.txt

10 grep 'Endosteal hyperostosis, Worth type\|,Intellectual disability, profound\|CD4-positive, alpha-beta memory T cell\|Cerebellar ataxia, Cayman type\|Female external genitalia in individual with 46,XY karyotype\|endometrial endometrioid adenocarcinoma, variant with squamous differentiation\|CD8-positive, alpha-beta T cell\|central memory CD4-positive, alpha-beta T cell\|effector memory CD4-positive, alpha-beta T cell\|naive thymus-derived CD4-positive, alpha-beta T cell\|CD4-positive, alpha-beta T cell\|Congenital muscular dystrophy, Ullrich type\|Congenital muscular dystrophy, Fukuyama type' Modified_EGAphenotype_after_zooma_final.txt > Modified_EGAphenotype_after_zooma_part1.txt

11 modify the Modified_EGAphenotype_after_zooma_part1.txt and combine Modified_EGAphenotype_after_zooma_part1.txt and Modified_EGAphenotype_after_zooma_part2.txt together

12 modify  c,hepatic failure, early-onset
           T3,3, 3', 
           malignant,malignant hyperthermia, susceptibility to
           T5,CD4-positive, CD25-positive
13 load the file into table and then update zooma_output set ontology_term = trim(ontology_term);
