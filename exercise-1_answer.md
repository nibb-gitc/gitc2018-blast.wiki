# Exercise-1 answer

解答例

## ex 1-1: mapping cDNA/EST to a genome

```
makeblastdb -in dmel-all-chromosome-r6.13.fasta -dbtype nucl -parse_seqids
blastn -query Dmel_nos-PA.nuc.fasta  -db dmel-all-chromosome-r6.13.fasta -evalue 1.0e-20 -outfmt 0
blastn -query Dmel_nos-PA.nuc.fasta  -db dmel-all-chromosome-r6.13.fasta -evalue 1.0e-20 -outfmt 6
```

（発展）format 6 のテーブルは、座標でソートするとわかりやすくなるだろう。

（コメント）blastはsplicingのacceptor/donor サイトの塩基配列ルールまでは考慮しないので大まかなイントロン・エクソン構造しかわからない。splicingを正確に知るには専用ソフトウェアを使う必要がある。２日目に解説する。

## ex 1-2: Homolog candidate search using BLASTP

build database
```
makeblastdb -in Cele.T00019.pep  -dbtype prot -parse_seqids
```

解法１ format 0
```
blastp -query ScATGgenes.aa.fasta -db Cele.T00019.pep -outfmt 0 -num_descriptions 1 -num_alignments 1
```
今回は便宜的にトップヒットをホモログとみなすことにしたので、-num_descriptions 1 -num_alignments 1 のオプションで、トップヒットのみを表示するように指定。

解法２a format 6

```
blastp -query ScATGgenes.aa.fasta -db Cele.T00019.pep -max_target_seqs 1 -outfmt 6
```

format 6,7 では、トップヒットのみの出力は -max_target_seqs 1 で実現する。

解法２b format 6
```
blastp -query ScATGgenes.aa.fasta -db Cele.T00019.pep -max_target_seqs 1 -outfmt "6 std stitle"
```
発展例として、標準的なformat6に加えて、ヒットした配列のdescriptionを表示させる。 -outfmt "6 std stitle"

## ex 1-3: annotate RNA-seq contigs using blastx

```
$ makeblastdb -in dmel-all-translation-r6.13.fasta -dbtype prot -parse_seqids
$ blastx -db dmel-all-translation-r6.13.fasta -query Trinity_Mcra_120.cdhit.600.fa -outfmt 0 -evalue 1.0e-8 > ex1-3.out.fmt0
$ blastx -db dmel-all-translation-r6.13.fasta -query Trinity_Mcra_120.cdhit.600.fa -outfmt 6 -evalue 1.0e-8 > ex1-3.out.fmt6
```

## ex 1-4: tblastn: mapping proteins to a genome

```
makeblastdb -in buchnera.genome.fasta -dbtype nucl -parse_seqids
tblastn -query Ec_dnak.pep.fasta -db buchnera.genome.fasta
```

## ex 1-5: pairwise alignment by BLAST

```
blastn -query NC_011137.1_neanderthal_mt.fast -subject NC_012920.1_human_mt.fasta 
```

## ex1-6: BLASTN -task option

肺炎クラミジア Chlamydophila pneumoniae のCWL029株と、GPIC株のゲノム全長を比較しなさい。-task で　megablast (default) , blastn, dc-megablast を指定したときで結果がどのように変わるだろうか。

* Seq1: CpneCWL029.NC_000922.uc.genome.fa
* Seq2: CpneGPIC.AE015925.uc.genome.fa

```
$blastn -task megablast -subject seq1 -query seq2 -outfmt 6
```
`-task` を blastn, dc-megablast に変えてみよう。ここではそれぞれ以下の３つの名前で結果ファイルを保存したとする。

* Cpne_compare_megablast.fmt6
* Cpne_compare_blastn.fmt6
* Cpne_compare_dc-megablast.fmt6

`-task` によって結果はどのように異るか？

blastn:
<img src="https://github.com/nibb-gitc/gitc2017-blast/raw/master/wiki_images/blastn.png" >

megablast (default):
<img src="https://github.com/nibb-gitc/gitc2017-blast/raw/master/wiki_images/mega.png" >

dc-megablast
<img src="https://github.com/nibb-gitc/gitc2017-blast/raw/master/wiki_images/dcmega.png" >


## ex 1-7: blastn: CRISPR off-target check

```
blastn -db dmel-all-chromosome-r6.13.fasta -query yCRISPR.fas  -task blastn -outfmt "6 std qseq sseq" -ungapped
```

ポイント１：queryを TTTTGGACACTGGAACCGNGG と、PAMサイトをNGGと指定するところがポイント。

ポイント２：queryが短いので-taskがデフォルトのmegablastでは取りこぼしてします。blastnを指定。

ポイント３：ギャップを許さない検索 -ungapped を指定。

ポイント４：結果が見やすいように出力フォーマットをカスタマイズ。

## ex 1-8: compare two closely related genome

```
blastn -query buchnera_Mp.genome.fasta -db buchnera.genome.fasta -outfmt 6 -task dc-megablast -evalue 1.0e-20 | sort -k7,7n
```

## ex 1-9: mapping a PacBio read to a genome

```
makeblastdb -in buchnera.genome.fasta -dbtype nucl -parse_seqids
blastn -query pacbio_example.fa -db buchnera.genome.fasta -outfmt 6 -task blastn
blastn -query pacbio_example.fa -db buchnera.genome.fasta -outfmt 0 -task blastn
```

