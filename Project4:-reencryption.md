Saif email:
Task Description:


Select all files from Audit_file where status is 28 or 58 and file_name ends with ".gpg"

Use ReS (via the ReS client code in Java) to place a reencrypted file in the staging area.


At this point we will need a new set of tables to monitor this process. This could be something similar to audit_file.

The process from this point will involve providing an entry in the Profiler database instructing FIRE to archive the file.

This process should then be monitored using the 'archive' table in profiler.

When the archive_location_id =2 (archived), the file should be marked as reencrypted and deleted from staging. This marking should happen in the new tables only.


If you can set this process up for one file using the current key then the actual key strategy can be worked out after the sucessful rencrypting and archiving of test files.

Pablo email:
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