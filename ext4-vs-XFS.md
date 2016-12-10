# Performances

Avant chaque test effectuer la commande :

`$ echo 3 | sudo tee /proc/sys/vm/drop_caches`

Test effectués sur un serveur Xeon 8 cœurs 3,7 GHz doté de 16 Go de RAM et d’un SSD.

| Commande | ext4 | XFS | ext4/XFS |
| --- | --- | --- | --- |
| du -hsc legi | 3'08" | 0'53" | 3,5 |
| find legi -type d \| wc -l | 3'06" | 0'56" | 3,3 |
| find . -name "*.xml" \| wc -l | 2'54" | 0'51" | 3,4 |
| tar xzf Freemium_legi_global.tar.gz | 2'26" | 1'18" | 1,9 |