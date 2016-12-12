**Saif email:**

Task Description:


Select all files from Audit_file where status is 28 or 58 and file_name ends with ".gpg"

Use ReS (via the ReS client code in Java) to place a reencrypted file in the staging area.


At this point we will need a new set of tables to monitor this process. This could be something similar to audit_file.

The process from this point will involve providing an entry in the Profiler database instructing FIRE to archive the file.

This process should then be monitored using the 'archive' table in profiler.

When the archive_location_id =2 (archived), the file should be marked as reencrypted and deleted from staging. This marking should happen in the new tables only.


If you can set this process up for one file using the current key then the actual key strategy can be worked out after the sucessful rencrypting and archiving of test files.

**Pablo email:**

I think we can work together in the ticket EGADLOAD-25 (https://www.ebi.ac.uk/ena/jira/browse/EGADLOAD-25). Alexander has implemented a new RES (Re-encryption service) that has a new API (described in the attached mail) and he wants to be sure that it would work for the archive process (that is based in a reencryption from GPG to AES256, checking the unencrypted md5, that is calculated by RES).

The archive pipeline has a dependency the "reencryptionServiceClient" (https://github.com/EbiEga/reencryptionServiceClient) that is a Java wrapper over the old RES API. My idea is add the code to manage the new API to the "reencryptionServiceClient", so once we have tested the new API we can change the archive pipeline easily to use it.

I'm adapting the "reencryptionServiceClient" structure to acomodate the new classes. My idea is to add the new classes and methods empty skeleton and a battery of tests. You will have to fill the skeleton with the actual code that will made pass the tests. Once this is done we can test with some real files. We will give the feedback about the new service and API to Alexander, and eventually we will update the pipeline to use the new service. Also we can use it for the archive reencryption Saif has explained in the other email, especially if the new service is faster than the old one.
Tomorrow morning I will push the empty skeleton and tests to github and will explain you how to build the project, run the tests, ...

The attached email:
Whenever you have a free minute, could you please see if the new RES service would work for you/archiving; (and if it works at all…)?
 
There is now an instance of the new service running on pg-ega-pro-02, -03, and -04 on port 9090.
 
The new service works slightly differently from the old one. Where in the old service you needed to POST a file re-encryption first and then stream it, with the new RES this is a single GET operation. For example:
 
curl –v -G http://pg-ega-pro-02:9090/file/ -d 'filePath=/homes/ega-prod/ngs_dev/test.txt' -d destinationFormat=aes128 -d destinationKey=abc > test.txt.cip
 
This curl command would take a plain file and encrypt it (storing the stream in file ‘test.txt.cip’). The response header of this call contains a new header field named “X-Session” and lists a UUID. This UUID can then be used to get the MD5s of this particular operation:
 
curl -G http://pg-ega-pro-02:9090/session/{uuid}
 
‘md5_1’ in the response is the MD5 of the input stream (should always be the decrypted MD5) and ‘md5_2’ then the MD5 of the (re-encrypted) output stream.
(You may still need to specify headers “Accept: application/json” or “Accept: application/octet-stream”, but I think it work without as well.)
 
These are the endpoints/parameters supported:
 
[GET] /stats/load
[GET] /file [sourceFormat, sourceKey, destinationFormat,
destinationKey, filePath, startCoordinate, endCoordinate]
[GET] /file/archive/{id}    [id, destinationFormat, destinationKey,
startCoordinate, endCoordinate]
[GET] /session/{session_id}
 
Please let me know if you have any question.. and if anything doesn’t work :)

**Solution**
get the archivePipline from the github and have a look at the stage 1's java code

**The RES page**

https://www.ebi.ac.uk/seqdb/confluence/pages/viewpage.action?pageId=29739621

** The RES usage command**
Vault Usage Example
 
The workflow is: (1) set up a re-encryption resource, (2) stream that resource. Setting up the resource produces a UUID, which is cached in RES and describes the details of what is to be streamed. The request is POSTed and the form contains these fields (key-value pairs):
 
    "filepath":""  // File - full path or relative path for Cleversafe
    "pathtype":""  // Type of Path: "Cleversafe" or "Absolute"
    "originformat":""  // Origin format: "AES256", "AES128", "SymmetricGPG", "PublicGPG", "Plain"
    "destinationformat":""  // Destination format: "AES256", "AES128", "SymmetricGPG", "PublicGPG_CRG", "Plain"
    "originkey":""  // Decryption Key - blank in most cases; determined by format
    "destinationkey":""  // (Re)Encryption Key (user supplied, or blank if PublicGPG_CRG/Plain is chosen)
 
So; if you want to decrypt a file, the values might be:
 
    "filepath":"/PROSTATE_SNP6/PD7445e.CEL.gpg "  // The relative file path (by which the Cleversafe metadata server knows the file)
    "pathtype":" Cleversafe "  // All of our archive is in Cleversafe
    "originformat":" SymmetricGPG "  // This is used for all GPG files in our archive. Cip files would be "AES256"
    "destinationformat":"Plain"  // You want to decrypt
    "originkey":""  // blank in this case, picked up from a file
    "destinationkey":""  // also blank, because you are decrypting
 
The appropriate RES curl call would then be:
 
curl -X POST -F filerequest='{"filepath":"/PROSTATE_SNP6/PD7445e.CEL.gpg","pathtype":"Cleversafe","originformat":"SymmetricGPG","destinationformat":"AES128","originkey":"","destinationkey":"abc"'} -H "Accept: application/json" http://pg-ega-pro-02:9124/ega/rest/res/v1/files
 
The result of this call will be a UUID that identifies this resource. For example:
 
e6ef0ec4-4f18-4561-ac17-55f3cd60fdbb
 
You can then start streaming that resource; the following curl call procudes a binary stream of the (in this case) unencrypted data, which could be redirected to a file, or consumed directly:
 
curl -H "Accept: application/octet-stream" http://pg-ega-pro-02:9124/ega/rest/res/v1/downloads/e6ef0ec4-4f18-4561-ac17-55f3cd60fdbb > _PROSTATE_SNP6_PD7445e.CEL
 
And at the end of the stream you can read the results produced by RES (e.g. that the MD5 you calculated on the stream matches the MD5 calculated by RES; or that the number of bytes matches, etc.). This is not required, just if you have to be sure that everything went correctly (as in the downloader, for example):
 
curl -H "Accept: application/json" http://pg-ega-pro-02:9124/ega/rest/res/v1/results/e6ef0ec4-4f18-4561-ac17-55f3cd60fdbb

**Saif's document about reencryption**
Archive Re-encryption


Introduction:
This document is meant to be a placeholder for the description and definition of the EGA archive re-encryption from GPG to AES256 project.
 This project will allow random access to files for subsequent access in cloud environments, and also facilitate users being able to download slices of bams for areas of particular genomic interest. 


Scope
Rough estimate of amount of data to be re-encrypted=1.3 petabytes


Query:
SELECT sum(file_size)/(1024*1024*1024*1024) from audit_file
where file_name like '%gpg%'
and archive_status_id=28
or archive_status_id=58


This is in  ~349241 files


Query:
SELECT
	count(stable_id)
FROM
	audit_file
WHERE
	file_name LIKE '%gpg%'
AND archive_status_id = 28
OR archive_status_id = 58




Process.


Option 1: The file is pulled from the archive, decrypted and placed in a new staging area in the vault. All QC tests/Value addition can then be performed on this file. The file can then be re-encrypted and placed back into the archive. The advantages of this option are (relative) simplicity of process. The disadvantages are the decrypted file will exist on our system (within the vault). This will take up space and has security implications.


Option 2:  The file is streamed out of the archive and the stream is multiplexed into QC/value addition processes. The advantages of this are that the file will not exist on our system at any point in a decrypted form. The disadvantages are that this process is far more complex to monitor.






Additional RES servers in the cluster.


Keys:
Options: One key (passphrase) per file. Each passphrase is then encrypted with a master key. This master key is changed on a regular basis. Encrypted passphrases are stored with each file.


Option 2: One key per a subset of files. The dataset is implausible as a unit as files can exist in multiple datasets.
