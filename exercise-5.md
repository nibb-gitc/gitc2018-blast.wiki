# Exercises 5

特に記載の無い限り、queryやdbのデータファイルは ~/data/SS 以下に。スクリプトは ~/scripts/SS に置いてあります。（Mac, bias5 ともに）。

解析は、data, scripts ディレクトリの下でおこなうのではなく、それぞれのexerciseごとにディレクトリをつくって、その下で作業すると良い。

## ex 5-6: Convert BED and visualize with IGV

[ex1-1](https://github.com/nibb-gitc/gitc2018-blast/wiki/exercise-1#ex-1-1-mapping-cdnaest-to-a-genome) の結果をゲノムブラウザ IGVで可視化しよう。

戦略。BLASTの結果をbed formatに変換。

```
blastn -query Dmel_nos-PA.nuc.fasta  -db dmel-all-chromosome-r6.13.fasta -evalue 1.0e-20 -outfmt 6 > ex5-6.blast.fmt6.txt
```

```
#[ex5-6.blast.fmt6.txt]
nos-PA	3R	100.000	473	0	0	470	942	19158513	19158985	0.0	874
nos-PA	3R	100.000	472	0	0	1	472	19157501	19157972	0.0	872
nos-PA	3R	99.628	269	1	0	938	1206	19159054	19159322	1.05e-137	492
```
blast format6 から bed への変換のRubyスクリプト blast6_to_bed.rb を用意した。（in ~/scripts/SS/）

```
$ ruby blast6_to_bed.rb ex5-6.blast.fmt6.txt > ex5-6.blast.fmt6.bed
```

```
#[ex5-6.blast.fmt6.bed]
3R	19158512	19158985	nos-PA	874.0	+
3R	19157500	19157972	nos-PA	872.0	+
3R	19159053	19159322	nos-PA	492.0	+
```

IGVを立ち上げる。

### Create genome

Menuから Genomes > Create .genome file ...

以下の入力を求められる。

* Unique identifier: 適当に入力、例えば、dmel-all-chromosome-r6.13
* Descriptive name: 適当に入力、例えば、dmel-all-chromosome-r6.13
* FASTA file: Genome のfastaファイル、今回の場合、dmel-all-chromosome-r6.13.fasta を選ぶ。

OKボタン。保存場所を聞かれるので、適当な場所を指定。

### Load BED file 

Menu から File > Load from File ...

ex5-6.blast.fmt6.bed を指定。

染色体3Rのヒットした辺りをズームアップする。

<img src="https://raw.githubusercontent.com/nibb-gitc/gitc2018-blast/master/wiki_images/IGV_1.png"  width="600">

## ex 5-1: Dot plot 1

肺炎クラミジア Chlamydophila pneumoniae のCWL029株と、GPIC株のゲノム全長をBLASTNで比較し、dotplotを描画することによって大規模な構造多型を視覚化しなさい。

戦略：BLASTNで２つのゲノムを比較し、format6のテーブル形式で出力。アライメントされた始点と終点の座標をもとに、Rのグラフィックス機能を使って描画。

* Seq1: CpneCWL029.NC_000922.uc.genome.fa
* Seq2: CpneGPIC.AE015925.uc.genome.fa

```
# blast search
blastn -task blastn -subject CpneCWL029.NC_000922.uc.genome.fa -query CpneGPIC.AE015925.uc.genome.fa -outfmt 6 > CpneCWL029.vs.CpneGPIC.blast.out.fmt6

# generate matrix 
ruby blast6_to_rplot1.rb CpneCWL029.vs.CpneGPIC.blast.out.fmt6 > CpneCWL029.vs.CpneGPIC.blast.out.fmt6.mat
```

start R

```
> dat <- read.delim("CpneCWL029.vs.CpneGPIC.blast.out.fmt6.mat")
> plot(dat, type="l", lwd=2)
```

<img src="https://github.com/nibb-gitc/gitc2017-blast/raw/master/wiki_images/blast6_to_rplot1.img1.png" width="400">

## ex5-2: Dot plot 2

ex5-1と同じ問題。ex5-1のdot plot描画を発展させ、blast bitscore よって色を変えてプロットするRスクリプトを自動生成する ruby script を書いてみました。

* script: blast6_to_rplot2.rb

```
blastn -task blastn -subject CpneCWL029.NC_000922.uc.genome.fa \
      -query CpneGPIC.AE015925.uc.genome.fa -outfmt 6 \
      > CpneCWL029.vs.CpneGPIC.blast.out.fmt6

ruby blast6_to_rplot2.rb CpneCWL029.vs.CpneGPIC.blast.out.fmt6 \
      > CpneCWL029.vs.CpneGPIC.blast.out.fmt6.plot.R
```
(R)
```
> source(“CpneCWL029.vs.CpneGPIC.blast.out.fmt6.plot.R”)

```
<img src="https://github.com/nibb-gitc/gitc2017-blast/raw/master/wiki_images/blast6_to_rplot2.img1.png" width="400">

## ex5-3: dotplot

ex1-8で解析した、buchnera.genome.fasta と、buchnera_Mp.genome.fasta　のアライメントを可視化しよう。

## ex5-4: Kablammo

ex1-2  Homolog candidate search using BLASTP の結果をKablammo で可視化しよう。

XML format で出力し、それをKablammoにアップロード

```
blastp -query ScATGgenes.aa.fasta -db Cele.T00019.pep –outfmt 5 \
   > out.xml 
```
URL: http://kablammo.wasmuthlab.org/

## ex5-5: sequenceserver

Sequenceserver をインストールし、線虫 C. elegans のタンパク質BLAST database を構築しよう。
C. elegans タンパク質のアミノ酸配列は、ex1-2 で使った, Cele.T00019.pep

```
#今回使うMacにはインストール済みなので以下のコマンドは実行する必要はない
$sudo gem install sequenceserver

# set up blastdb
$makeblastdb -in Cele.T00019.pep  -dbtype prot –parse_seqids

# start server
$sequencesever
```
Access sequencesever with web browser => http://localhost:4567

ex1-2でコマンドラインで行った解析のうち１〜２つのシーケンスを、sequenceserver上でBLAST検索する。グラフィカルな実行結果を確認する。