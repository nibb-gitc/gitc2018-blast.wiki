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

Dmel_nos-PA.pep.fasta 