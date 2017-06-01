ssh pg-vault-001
source /nfs/ega/private/ega/production/CVS/ega-configurations/.production_bashrc

perl /net/pg-isilon12/ega/private/ega/production/CVS/ega-audit-v3/scripts/Release_dataset_to_live.pl -dataset <dataset stable_id> -f
