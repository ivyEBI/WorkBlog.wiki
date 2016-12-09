**Description** ticket EE54 & 56

Add and/or verify the file formats specified for array based datasets found in Audit and make them available for the web. And also pull the file_type from audit_file, but use the ERAPRO defined value in preference where both exist and disagree. This will be values such as 'Raw', 'Genotype' for newer AF's. For other values I think we should default to 'Misc' or something as the only way to get this is via a reg-exp which will take a lot of development.I have created a view in EGAPRO with a derived_file_type column which is the file_type derived from the file_name in audit_file: audit_mirror.vw_audit_file_derived_types. This has a list of known file types which it attempts to match to, if it fails the type is 'misc'. The list of known file types is in table
egapro.array_file_type_to_display. This ensures that we have a 'controlled' set of file_types on display.

E54 description

See screenshots.
Please populate the file format column in the 'dataset_screenshot'. The file format can be taken from the analysis or run xml, for example:


<FILES>

<FILE filename="UK10K_SCOOP5013826.vcf.gz" filetype="vcf" checksum_method="MD5" checksum="980aad09354c5bc984e23d2f74efdf3b" unencrypted_checksum="641127f130e67cf39a65a5e245c9ecb"/>

</FILES>

An additional column should be added to the dataset table (see screenshot, 'dataset table'), which should indicate the file formats that are found within the dataset. In most cases, datasets are homogenous. Although this is not always the case.

**Q&A**
* the file type is for each file, so for a dataset I have to select all the types for its files and join them in a comma separated list, correct?Yes. I have created a view with the data in the correct format - audit_mirror.vw_dataset_array_file_type.
Once we have done an initial import we could filter by 'file_updated' to speed up the query.
I have changed 'misc' to 'other' also:

{{txt	EGAD00000000001

cel,other,txt	EGAD00000000002

txt	EGAD00000000017

txt	EGAD00000000018

txt	EGAD00000000019

txt	EGAD00000000020

txt	EGAD00000000024

other,txt	EGAD00000000027

srf	EGAD00001000001

srf	EGAD00001000002}}

*the view ega.vw_dataset_filetype in ERAPRO is now correct.
Can you check there are not duplicate dataset rows?

There are no repeated datasets now in the view. The view now also array data, and I don't need to use the view audit_mirror.vw_audit_file_derived_types, correct?

The view above is just runs / analyses. It does not include array datasets. These need adding from audit_mirror.vw_dataset_array_file_type. The ERAPRO ega.vw_dataset_filetype view is mapped to EGAPRO via a foreign table to an integrated view should be easy to create using string_agg() in postgresql if necessary.

Ok, I'm updating the data now. If a dataset has type "other" in w_dataset_filetype, should I use the type from vw_dataset_array_file_type?

The example The dataset EGAD00001001842 has file_types 'other' in erapro.vw_dataset_filetype and 'other,png,vcf' in audit_mirror.vw_dataset_array_file_type. Which one is more accurate? If they are different should I use always the erapro value? (in this case 'other')

OK. Assume ERAPRO is correct in the first instance.
We will need a ticket to aggregate over both databases - therefore build a single view in EGAPRO which pulls file type and dataset from both runs and analyses in ERAPRO, unions with the list of array datasets file types and runs distinct string_agg to get a non-redundant csv list across databases.

More file types to add (if they have not already been added):
tped - tplink related
tfam - tplink related
scores - tplink related
csv - platform or chip file
egt - IDAT related
gen - genotype file for illumina
int - signal intensity file

The view is ready: select * from egapro.vw_dataset_aggregate_file_type
Definition:
create or replace view egapro.vw_dataset_aggregate_file_type as (
select string_agg(distinct file_type,',')as file_types,dataset_stable_id from (
select distinct file_type, dataset_stable_id from audit_mirror.vw_dataset_derived_file_type
union
select distinct filetype as file_type, ega_dataset_id as dataset_stable_id from erapro_mirror.vw_ega_file_dataset
) a 
group by a.dataset_stable_id);

This is the ticket that we talked about yesterday in the meeting. Basically,we have to import the file type from a view in EGAPRO (vw_dataset_aggregate_file_type) to the dataset table in the web database. We have to use egadev (that is a postgresql database that have live imports from all other ega databases) to update the values in that column so if we make a change in one of the primary sources (ERAPRO, audit), this is reflected in the web.

Using egadev, assure that the file_types column in the dataset table of the website database is updated and contains the same value that is in egapro.vw_dataset_aggregate_file_type for every dataset.
 I've seen that the website_prod_mirror.dataset table does not contain the file_types column, what makes me think is not updated. Can you refresh that mirror?
This can be done in many different ways:
An script triggered by a cron that looks for differences and update the values
A new view in egadev for datasets, with all the columns needed by the web (
Dataset Accession,Technology,Samples,File Types) and make drupal reads that view instead of the dataset table in the web DB... can this be done 

Some PL/SQL or view that looks for differences and fix the data, like the ones used for fixing the sample counts in the web... can you point us some example 

A trigger in egadev to launch some of those fixes... like the data is read from a view, I'm not sure if we can add a trigger for that, what do you think 

 I have updated website_prod_mirror.dataset table to now include file_types.
For the fixes we have been using a PL/SQL procedure which is called by a cron. An example is the fix sample counts cron, which runs off pg-vault-003, using this script /nfs/ega/private/ega/work/pagarcia/alerts/fixSampleCounts.sh
The script itself logs its results, but also calls the procedure ega_monitor.fix_web_sample_counts() - other fix procedures are also on ega_monitor.

**How to solve the problem**
connect to the postgre database, there is a mirror of erapro and audit, try to compare them and update them. /nfs/ega/private/ega/work/config/.databases is the detail of the psql. I made a file /nfs/ega/private/ega/work/ivy/code/file_update which is the PL code to create a function in PostgreSQL. 

Write a bash code, integrate the PL code in it, which is /nfs/ega/private/ega/work/ivy/code/FileUpdate.sh. It should be submitted to cron and run every month. 