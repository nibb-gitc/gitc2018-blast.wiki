#### p8 / bottom / 2. Search
```
[Error]
-outformat 6

[Correct]
-outfmt 6
```

#### p37 / bottom
```
[Error]
% ssh bias5.nibb.ac.jp

[Correct]
% ssh user_name@bias5.nibb.ac.jp
```

#### p38 / bottom
```
[Error]
% **ls query_sce**
spo.1 spo.2 spo.3 ...

[Correct]
% **ls query_sce**
sce.1 sce.2 sce.3 ...
```


#### p51 / bottom
```
[Error]
% perl filter_blast.pl sce-spo.blast

[Correct]
% filter_blast.pl sce-spo.blast
```

#### p59 / bottom / 3. Start server
```
[Error]
$ sequencesever

[Correct]
$ sequenceserver
```

#### p72 / bottom
```
[Error]
% makeblastdb -in sce+spo.fas -out sce+spo

[Correct]
% makeblastdb -in sce+spo.fas -out sce+spo -dbtype prot
```
#### p81 / bottom
```
[Error]
$ exonerate --model est2genome --bestn 1 Dmel_nos-PA.nuc.fasta Dmel_genome.3R.fasta

[Correct]
$ exonerate --model est2genome --bestn 1 Dmel_nos-PA.nuc.fasta dmel-all-chromosome-r6.13.fasta
```

#### p82 / top
```
[Error]
$ exonerate --model est2genome --bestn 1 Dmel_nos-PA.nuc.fasta Dmel_genome.3R.fasta

[Correct]
$ exonerate --model protein2genome --bestn 1 Dmel_nos-PA.pep.fasta dmel-all-chromosome-r6.13.fasta
```

#### p89 / bottom
Search のコマンド
```
[Error]
$ interproscan.sh  -I proteins.fasta -f XML,TSV --goterms --pathways

[Correct]
$ interproscan.sh  -i HsFoxP2.NP_01166237.aa.fas -f XML,TSV --goterms --pathways --appl pfam
```