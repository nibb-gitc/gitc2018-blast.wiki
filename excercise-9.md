# Exercise 9

特に記載の無い限り、queryやdbのデータファイルは ~/data/SS 以下にあります。スクリプトは ~/scripts/SS に置いてあります。（Mac, bias5 ともに）。

## ex9-1: blastdb_alias: Aggregate multiple BLAST databases

既存の複数のblastdbを一つのデータベースに統合する。

キイロショウジョウバエ、センチュウ、マウスのタンパク質アミノ酸配列のblastdbがそれぞれの生物種ですでに作成済みとする。この3つのblastdbを一つにまとめて、"model organism blastdb" として活用したい。

### 前提

* Dmel_nos-PA.pep.fasta
* Cele.T00019.pep
* mouse_proteins.pep

に対するblastdbがすでにカレントディレクトリに作成されているとする。

（参考）新たに作成する場合
```
makeblastdb -in FASTA_FILE -dbtype prot -parse_seqids
```

### Build a combined blastdb

```
blastdb_aliastool -dblist "dmel-all-translation-r6.13.fasta Cele.T00019.pep mouse_proteins.pep.fasta" \
  -dbtype prot -out model_animals_prot -title "Dmel Cele Mmus proteins"
```

model_animals_prot.pal というファイルが生成される。

### Try to use the blastdb

Dmel_nos-PA.pep.fasta をqueryに、新たに作成した "model organism blastdb" に対してblastしてみよう。

```
blastp -db model_animals_prot -query Dmel_nos-PA.pep.fasta
```

Results
```
                                                                    Score     E
Sequences producing significant alignments:                          (Bits)  Value

FBpp0083146  type=protein; loc=3R:join(19157501..19157972,1915851...  831     0.0
FBpp0307025  type=protein; loc=3R:join(19157501..19157539,1915759...  783     0.0
Q80WY3  Nanos homolog 1 OS=Mus musculus GN=Nanos1 PE=2 SV=2           82.0    5e-17
P60324  Nanos homolog 3 OS=Mus musculus GN=Nanos3 PE=1 SV=1           72.4    3e-14
Q0VDU5  Nanos homolog 3 OS=Mus musculus GN=Nanos3 PE=2 SV=1           72.0    3e-14
P60322  Nanos homolog 2 OS=Mus musculus GN=Nanos2 PE=1 SV=2           70.5    4e-14
cel:CELE_R03D7.7  nos-1; NanOS related                                48.9    1e-05
cel:CELE_Y53C12B.3  nos-3; NanOS related                              47.8    3e-05
cel:CELE_ZK1127.1  nos-2; NanOS related                               36.6    0.076
...
```
ショウジョウバエの自分自身にヒットしていること、mouse, C. elegans のホモログにヒットしていることがが確認できた。


## ex9-2: blastdb_alias: Create a subset of a BLAST databases 

既存の1つのblastdbからサブセットのデータベースを作成する。

キイロショウジョウバエ、センチュウ、マウスのタンパク質アミノ酸配列のblastdbがそれぞれの生物種ですでに作成済みとする。この3つのblastdbを一つにまとめて、"model organism blastdb" として活用したい。

### 前提

* Dmel_nos-PA.pep.fasta
* Cele.T00019.pep
* mouse_proteins.pep

に対するblastdbがすでにカレントディレクトリに作成されているとする。

（参考）新たに作成する場合
```
makeblastdb -in FASTA_FILE -dbtype prot -parse_seqids
```

### Build a combined blastdb