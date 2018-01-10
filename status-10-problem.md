1 run the reencryption code, then push the file to 1, if it doesn't work then 2

2 curl -X POST -F filerequest='{"filepath":"/nfs/ega/public/box/ega-box-380/GoT2D.chr19.final_integrated_snps_indels_sv_beagle_thunder_2874_20121121.vcf.gz.gpg","pathtype":"Absolute","originformat":"PublicGPG","destinationformat":"AES256","originkey":"","destinationkey":
"ldjkfhgi789w465tjhbdf"}' -H "Accept: application/json" http://pg-ega-pro-02:9124/ega/rest/res/v1/files
The destinationkey is cat /nfs/ega/private/ega/production/CVS/ega-configurations/keys/CGP_internal to get it, before cat, should use source file

3 