eg
A requester has raised that a Blueprint dataset (#EGAD00001002430) may be wrong in terms of internal structure.
There are available files that do not appear in the XMLs. When checking the databases I can see that:
There are 42 files in ERAPRO
There are 62 files in Audit
There are 62 files in the streamer

1 run the perl  revamp_dataset.pl -dataset EGAD00001002430 under /nfs/ega/private/ega/production/CVS/ega-audit-v3/scripts, which is to delete all these record in audit

2 run the import packets to datasets