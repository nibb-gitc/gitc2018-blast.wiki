# Exercises

特に記載の無い限り、queryやdbのデータファイルは ~/data/SS 以下に。スクリプトは ~/scripts/SS に置いてあります。（Mac, bias5 ともに）。

解析は、data, scripts ディレクトリの下でおこなうのではなく、それぞれのexerciseごとにディレクトリをつくって、その下で作業すると良い。

## ex 1-1: mapping cDNA/EST to a genome

blastn の練習。キイロショウジョウバエのnos遺伝子のORFの配列が手元にある。この遺伝子が、ゲノム上のどこにあるのか、また、エクソン／イントロン構造はどのようになっているのか、を大まかに把握したい。blastn を使って調べよ。

* query: Dmel_nos-PA.nuc.fasta
* db: dmel-all-chromosome-r6.13.fasta

Q1: 何番染色体にありますか？

Q2: エクソンはいくつありますか？


## ex 1-2: Homolog candidate search using BLASTP

blastp の練習。

大隅先生は酵母のオートファジー遺伝子を13個同定した。以下の、ScATGgenes.aa.fasta　は、その13の酵母オートファジータンパク質のアミノ酸配列である。これらオートファジー遺伝子の線虫ホモログを探索したい。Cele.T00019.pep は線虫の全タンパク質の配列セットである。ホモログを正確に同定するにはオーソログ解析を行う必要があるが（2日目のセッション）、ここでは簡単のため、ベストヒットを「ホモログ候補」と見なす。

* query: ScATGgenes.aa.fasta
* db: Cele.T00019.pep

Q1: BLASTPの結果から、13の酵母に対応する線虫ホモログをそれぞれ列記せよ。

Q2: (option) Q1の結果を文献で確認せよ。http://www.wormbook.org/chapters/www_autophagy/autophagy.html

## ex 1-3: annotate RNA-seq contigs using blastx

blastx の練習。

ソラマメアブラムシのRNA-seqを行いイルミナのショートリードのシーケンスデータを得、それらをTrinityでde novo assembleした。`Trinity_Mcra_13.600.fa` はアセンブル結果のコンティグ配列の一部（13シーケンスが含まれる）である。これらがどのような遺伝子をコードしているかを知りたい。モデル昆虫であるショウジョウバエのタンパク質データベースに対してBLASTによるsimilarity searchを行う事により、それぞれのコンティグ配列がコードしている遺伝子を推定する。

* query: Trinity_Mcra_13.600.fa
* db : dmel-all-translation-r6.13.fasta [ショウジョウバエ全コーディング遺伝子の翻訳アミノ酸データ。FlyBaseより。]


## ex 1-4: mapping proteins to genome using tblastn

tblastn の練習

ゲノムのアセンブルが完了した後、どこにどのような遺伝子がコードされているか遺伝子予測・アノテーションする戦略のひとつとして、近縁種の遺伝子をゲノムにマッピングする方法があり、とても有効である。ここでは、Buchneraのゲノムのどこにdnak遺伝子がコードされているかを、大腸菌のDnaKタンパク質のアミノ酸配列をもとに予測する。（ブフネラと大腸菌はともにγプロテオバクテリアに属する近縁なバクテリアである）。

* query: Ec_dnak.pep.fasta
* db: buchnera.genome.fasta

## ex 1-5: pairwise alignment by BLAST

pairwise BLASTの練習。

ヒトのミトコンドリアゲノムと、ネアンデルタール人のミトコンドリアゲノムをpairwise alignmentしよう。

* seq1: NC_012920.1_human_mt.fasta [human mitochondria]
* seq2: NC_011137.1_neanderthal_mt.fast [neanderthal mitochondria]

Q1: How much % identity?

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



## ex 1-7: blastn: CRISPR off-target check

blastn応用例

キイロショウジョウバエ yellow geneをCRISPR/Cas9 ゲノム編集によりノックアウトするために、TTTTGGACACTGGAACCGNGG　をターゲットサイトとするsgRNAを設計した。off-targetがサイトがゲノム上のほかにないか調べたい。

* query: query: yCRISPR.fas
* db: dmel-all-chromosome-r6.13.fasta

## ex 1-8: compare two closely related genome

近縁な2つのバクテリアゲノムの全長をアライメントする。buchnera.genome.fasta はエンドウヒゲナガアブラムシの共生バクテリアの全長ゲノムである。buchnera_Mp.genome.fasta　はモモアカアブラムシの共生バクテリアの全長ゲノムである。この２つをアライメントせよ。

blastnの-taskオプションを変えて結果がどう変わるかもしらべてみよう。


## ex 1-9: mapping a PacBio read to a genome
blastn の練習。バクテリア Buchnera aphidicola のゲノムを解読するために、一分子DNAシーケンサー PacBio　のロングリードの配列データを得た。pacbio_example.fa はその1つのリードである。ゲノムにマッピングせよ。

ヒント：PacBioのリードは正確性が低いことで知られている。このことを念頭にオプションを設定する必要がある。

* query: pacbio_example.fa
* db: buchnera.genome.fasta

Q1: BLASTの結果から、このPacBio read の塩基の正確性はおおよそどれくらいといえるか。

Q2: アライメントの結果から、pacbio readの特性について議論せよ。

***
[[解答例|exercise-1_answer]]