# Case study 1: ソラマメアブラムシの遺伝子アノテーション 

目的：非モデル昆虫「ソラマメアブラムシ」_Megoura crassicauda_  の網羅的遺伝子レパートリーを構築し、それらの機能アノテーションを行う。

実験・解析の経過：ソラマメアブラムシから抽出したRNAで、Illumina MiSeqによるRNA-seqを行った。Trinityによるde novo assembly を行い、その結果 21,730のcontigsが得られた。その中からORFを推定したところ、16,968のcoding genesが推定された。 (Shigenobu et al., unpublished)

実戦演習課題：上記の解析で推定されたcoding genesの中から、本コースの練習用に400遺伝子を抽出した。これらをアミノ酸配列に翻訳した配列を
''MEGCR_proteins400.pep.fasta'' として用意した。それぞれのタンパク質がどのような機能を持っているか、BLAST等今回のトレーニングコースで学んだ技術を駆使してアノテーションせよ。 

## Data

dataは~/data/SS以下に、scriptsは~/scripts/SS以下にある。

* MEGCR_proteins400.pep.fasta

ソラマメアブラムシ RNA-seq Trinity assembly => ORF prediction => translation したもの。今回はトレーニングコースの時間内に終わるように、その中から400遺伝子だけを抽出したものを用意した。


## 戦略1: BLAST nr

NCBI nr (non-redundant protein database) に対するBLAST検索を行う。

* 1) NCBI nrに対するBLAST検索を行う。ただし、今回は計算済みのタブ区切りテキストを提供する。
* 2) description line を取得する。
* 3) トップヒットした配列の生物種とtaxonomy information を得る。

本解析は、nrデータベースが整備されているbias5で行うこと。

### data

今回はBLAST nr 解析済みのタブ区切りテキストを提供する。

  * MEGCR_proteins400.pep.fasta.vs.nr.blast.fmt7.2017.txt

MEGCR_proteins400.pep.fasta をNCBI nrに対すしてBLAST検索を行った結果。検索条件は、outfmt = 7; 各queryの検索につきトップ10ヒット。

ちなみに、上記nr検索に使ったBLAST実行スクリプトは以下のとおり、

```bash
QUERY=%%YOUR_QUERY_FASTA%%
DB=/bio/db/blast/db/nr
OUTF=`basename $QUERY`.vs.nr.blast.fmt7.txt

NCPU=8
EVALUE=1.0e-4

FORMAT="7 std"

blastp -query $QUERY \
-db  $DB \
-evalue $EVALUE \
-num_threads $NCPU \
-soft_masking yes  \
-seg yes \
-outfmt "$FORMAT" \
-max_target_seqs 10 \
-out $OUTF \
```

### prep

outfmt = 7 を6に変換しておく。

```
grep -v "^#" MEGCR_proteins400.pep.fasta.vs.nr.blast.fmt7.2017.txt  \
  > MEGCR_proteins400.pep.fasta.vs.nr.blast.fmt6.2017.txt
```

各queryベストヒットのみを抽出する。(rubyスクリプト　extract_bestHSP_blastfmt6.rb 　を用意してある。)

```
ruby scripts/extract_bestHSP_blastfmt6.rb MEGCR_proteins400.pep.fasta.vs.nr.blast.fmt6.2017.txt > MEGCR_proteins400.pep.fasta.vs.nr.blast.fmt6.top
```

別解：ベストヒットの抽出は、awkのワンライナーでも良い。テキストp.49参照

```awk
awk 'prev!=$1{print; prev=$1}' MEGCR_proteins400.pep.fasta.vs.nr.blast.fmt6.2017.txt
```

### Retrieve description and taxonomy information 

standard format6 にはhitした遺伝子のIDのみが含まれ、description や taxonomy 情報は含まれない。IDをもとにdescription や taxonomy情報をblast nr database から抽出する。

まず、queryとなるIDだけを抽出する。
```
$cut -f 2 MEGCR_proteins400.pep.fasta.vs.nr.blast.fmt6.top > tmp.ids
```
blastdbcmdを使って、description や taxonomy情報を取得する。
今回は、%i (ID), %t (title = description), %T (taxid), %S (scientific name), %K (taxonomic super kindom) をタブ区切りテキストで出力する。

```
$blastdbcmd -target_only -db nr -entry_batch tmp.ids -outfmt "%i   %t      %T %S      %K" > tmp.ann
```
(注)-outfmtオプションの %iや%tの間はタブ。control-v を入力後、タブを入力する。

```
paste MEGCR_proteins400.pep.fasta.vs.nr.blast.fmt6.top tmp.ann \
  > MEGCR_proteins400.pep.fasta.vs.nr.blast.fmt6.top.ann
```

（上ではpasteで2つのテーブルを結合したが、pasteコマンドのみではID対応の整合性は自動でチェックされないなどミスが入り込む余地がある。実際の解析においては、整合性をチェックするステップを追加するか、テーブル結合の際pasteコマンドではなくスクリプトを書いて結合するほうがよい。Perlを使う場合はテキストp.54を参照。）

参考のために、queryのIDと引っ張ってきたIDが同一かどうか、つまりテーブルの１列目と13列目のaccession IDがidenticalかどうかをチェックするrubyのワンライナースクリプトを示す。

```ruby
$ruby -F"\t" -ane 'id1=$F[1].split(/\|/)[-1]; id2=$F[12].split(/\|/)[-1]; p [id1, id2, id1 == id2]' \
MEGCR_proteins400.pep.fasta.vs.nr.blast.fmt6.top.ann

(# outputs)
["XP_022183371.1", "XP_022183371.1", true]
["XP_015365033.1", "XP_015365033.1", true]
["XP_001950788.1", "XP_001950788.1", true] #もしIDが異なっていたらfalseと表示される。
...
```


これでアノテーション情報つきBLAST result table 完成

less 等で中身を確認しよう。

Q1. トップヒットがBacteriaのものを抽出せよ。それらはコンタミかもしれない。

Q2. トップヒットの生物種の数を集計をせよ

```
 cut -f 16 MEGCR_proteins400.pep.fasta.vs.nr.blast.fmt6.ann.top.txt | sort | uniq -c
      1 Acromyrmex echinatior
    208 Acyrthosiphon pisum
     16 Buchnera aphidicola
      1 Buchnera aphidicola (Diuraphis noxia)
     37 Diuraphis noxia
      2 Hordeum vulgare subsp. vulgare
      1 Pediculus humanus corporis
      2 Sitobion avenae
      1 Trachymyrmex zeteki
```
ちなみに上は1年前の結果。

## 戦略2: モデル生物のホモログのアノテーション情報を利用する

基本戦略：機能アノテーションが充実しているモデル生物を軸にアノテーションを行う。

1) モデル昆虫 Drosophila melanogaster のタンパク質データベースに対するBLAST検索を行う。トップヒットの遺伝子をホモログと見なす。

2) D. melanogaster ホモログのGene Ontology (GO) termをソラマメアブラムシにアサインする。

戦略１の解析は、Mac, bias4どちらでも可能。

### data 

* D. melanogaster 全タンパク質配列（flybase）: dmel-all-translation-r6.13.fasta
* D. melanogaster GO term annotation file: gene_association.fb


### BLAST search

タブ区切りフォーマットでBLAST結果を出力せよ。各検索、ベスト3を出力せよ。evalue cutoffは今回は1.0e-5とせよ。

```
$ makeblastdb -in dmel-all-translation-r6.13.fasta -dbtype prot -parse_seqids
$ blastp -query MEGCR_proteins400.pep.fasta -db dmel-all-translation-r6.13.fasta -num_threads 8 \
  -max_target_seqs 3 -evalue 1.0e-5 -outfmt 6 > MEGCR_proteins400.pep.vs.dmel-all-translation-r6.13.blout6.txt 
```

Q: query の　400 contig のうちいくつが、ショウジョウバエの遺伝子とヒットしましたか？

A: 242

[解説]
```
cut -f 1 MEGCR_proteins400.pep.vs.dmel-all-translation-r6.13.blout6.txt |uniq |wc
    242     242    4114
```

各queryに対し、ベストヒットひとつのみを抽出せよ。

* rubyスクリプト　extract_bestHSP_blastfmt6.rb 　を用意してある。（awkでコマンドライン1行でも実現可能）。

[extract_bestHSP_blastfmt6.rb]
```ruby
query_prev = nil

ARGF.each do |l|
  a = l.chomp.split(/\t/)
  query = a[0]
  puts l unless query_prev == query
  query_prev = query
end
```

```
ruby extract_bestHSP_blastfmt6.rb MEGCR_proteins400.pep.vs.dmel-all-translation-r6.13.blout6.txt \ 
  > MEGCR_proteins400.pep.vs.dmel-all-translation-r6.13.top.txt
```

### Retrieve description line

```
$ cut -f 2 MEGCR_proteins400.pep.vs.dmel-all-translation-r6.13.top.txt \
  > MEGCR_proteins400.pep.vs.dmel-all-translation-r6.13.top.txt.hitids

$ blastdbcmd -db dmel-all-translation-r6.13.fasta \
  -entry_batch MEGCR_proteins400.pep.vs.dmel-all-translation-r6.13.top.txt.hitids \
  -outfmt "%i	%t" \
  > MEGCR_proteins400.pep.vs.dmel-all-translation-r6.13.top.txt.hitids.desc
```

ふたつのファイルをマージしたければ

```
$ paste MEGCR_proteins400.pep.vs.dmel-all-translation-r6.13.top.txt MEGCR_proteins400.pep.vs.dmel-all-translation-r6.13.top.txt.hitids.desc
```

### GO term assignment

Look at ''gene_association.fb''

フォーマットを確認。

gene_association.fbファイルでは、FBgn IDをキーにして、GO termがついている。一方、BLASTPに使ったDmel protein databaseはIDがFBpp*である。FBpp => FBgn ID変換する必要がある。どうすればよいだろうか。

fasta header lineにfbgn idが必ず記載されている。

fbgn idのみ抽出する。いろいろ方法はあるが今回はgrepコマンドを使う。

```
$ grep -o --perl "FBgn\d+" MEGCR_proteins400.pep.vs.dmel-all-translation-r6.13.top.txt.hitids.desc 
  > tmp.fbgn

$ paste MEGCR_proteins400.pep.vs.dmel-all-translation-r6.13.top.txt tmp.fbgn 
  > MEGCR_proteins400.pep.vs.dmel-all-translation-r6.13.top.fbgn.txt

```

[MEGCR_proteins400.pep.vs.dmel-all-translation-r6.13.top.fbgn.txt]
```
M0021821_MEGCR01        FBpp0311879     75.504  645     137     8       1       633     80      715     0.0     1021    FBgn0029128
M0021843_MEGCR01        FBpp0311959     34.887  751     415     18      1       695     82      814     5.53e-136       420     FBgn0263005
M0021845_MEGCR01        FBpp0289196     70.126  713     164     3       85      749     73      784     0.0     1063    FBgn0259247
M0021854_MEGCR01        FBpp0084786     70.579  656     181     6       126     776     204     852     0.0     947     FBgn0039632
...
```

3-1-2: assign GO terms

[file ruby assign_go.rb]
```ruby
input = ARGV[0]
nth_geneid = 12

go_source = "gene_association.fb"

## load go <=> gene association
gene2go = Hash.new
File.open(go_source).each do |l|
  next if /^\!/.match(l)
  a = l.chomp.split(/\t/)
  go = a[4]
  gene = a[1]

  unless gene2go.has_key?(gene)
    gene2go[gene] = []
  end

  gene2go[gene] << go
end

## process input file and assign go terms
File.open(input).each do |l|
  a = l.chomp.split(/\t/, -1)
  fbgn = a[nth_geneid]
  gos = gene2go.fetch(fbgn,[]).sort.uniq
  puts [a, gos.join(";")].flatten.join("\t")
end
```

```
ruby assign_go.rb MEGCR_proteins400.pep.vs.dmel-all-translation-r6.13.top.fbgn.txt \
 > MEGCR_proteins400.pep.vs.dmel-all-translation-r6.13.top.fbgn.go.txt
```

```
M0021821_MEGCR01        FBpp0311879     75.504  645     137     8       1       633     80      715     0.0     1021    FBgn0029128     GO:0003383;GO:0003674;GO:0007015;GO:0007160;GO:0016324;GO:0016476
M0021843_MEGCR01        FBpp0311959     34.887  751     415     18      1       695     82      814     5.53e-136       420     FBgn0263005     GO:0008376;GO:0019233;GO:0032580
M0021845_MEGCR01        FBpp0289196     70.126  713     164     3       85      749     73      784     0.0     1063    FBgn0259247     GO:0005507;GO:0016491;GO:0040003;GO:0055114
...
```

done!