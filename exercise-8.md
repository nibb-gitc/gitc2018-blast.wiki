# Exercise 

特に記載の無い限り、queryやdbのデータファイルは ~/data/SS 以下にあります。スクリプトは ~/scripts/SS に置いてあります。（Mac, bias5 ともに）。

## ex8-1: map cDNA onto genome using exonerate

Intron/exon構造を考慮してtranscriptをゲノムにマッピングする。（BLASTでは不可能なdonor/acceptor siteのGU/AGルールを考慮するマッピングソフトウェアが必要）
Exonerate を使う

キイロショウジョウバエのnos遺伝子のORFの配列が手元にある。ゲノムにマッピングせよ。(ex1-1と同じ問題)

* file: query: Dmel_nos-PA.nuc.fasta
* file: db: dmel-all-chromosome-r6.13.fasta
* program: exonerate [bias4上で解析してください。Macにはインストールされていません。]

```
exonerate --model est2genome --bestn 1 Dmel_nos-PA.nuc.fasta dmel-all-chromosome-r6.13.fasta
```
modelオプションで est2genomeを指定するのがポイント。

Result

```
Command line: [exonerate --model est2genome --bestn 1 Dmel_nos-PA.nuc.fasta Dmel_genome.3R.fasta]
Hostname: [bias4-login]

C4 Alignment:
------------
         Query: nos-PA type=CDS; loc=3R:join(19157501..19157972,19158516..19158985,19159059..19159322); name=nos-RA; dbxref=FlyBase:FBpp0083146,FlyBase_Annotation_IDs:CG5637-PA,REFSEQ:NP_476658,GB_protein:AAF55641,UniProt/Swiss-Prot:P25724,FlyMine:FBpp0083146,modMine:FBpp0083146; MD5=7d39eb2e0e327b4742a7a90398f86fca; length=1206; parent=FBgn0002962,FBtr0083732; release=r6.13; species=Dmel;
        Target: 3R type=golden_path_region; loc=3R:1..32079331; ID=3R; dbxref=GB:AE014297,GB:AE014297,REFSEQ:NT_033777; MD5=420540d26d86fbf14185d2f2d68af9c4; length=32079331; release=r6.13; species=Dmel;
         Model: est2genome
     Raw score: 6024
   Query range: 0 -> 1206
  Target range: 19157500 -> 19159322

        1 : ATGTTCCGCAGCAACTTGGAGGGCAGTGGCGCAGCAGCAGTAGGTGTTGCAAAT :       54
            ||||||||||||||||||||||||||||||||||||||||||||||||||||||
 19157501 : ATGTTCCGCAGCAACTTGGAGGGCAGTGGCGCAGCAGCAGTAGGTGTTGCAAAT : 19157554

       55 : CCCCCCTCGTTGGCTCAGTCTGGAAAGATTTTCCAATTGCAGGATAACTTTTCT :      108
            ||||||||||||||||||||||||||||||||||||||||||||||||||||||
 19157555 : CCCCCCTCGTTGGCTCAGTCTGGAAAGATTTTCCAATTGCAGGATAACTTTTCT : 19157608

      109 : GCTTTTCACGCCAGAGGAGGGCTCAACATTCTGGGCCTGCAGGACATGTATTTG :      162
            ||||||||||||||||||||||||||||||||||||||||||||||||||||||
 19157609 : GCTTTTCACGCCAGAGGAGGGCTCAACATTCTGGGCCTGCAGGACATGTATTTG : 19157662

      163 : GATACCAGTGGGGCCAACTCGTCGGCCACTTTGAGTCCGCCCATTACGCCGGTG :      216
            ||||||||||||||||||||||||||||||||||||||||||||||||||||||
 19157663 : GATACCAGTGGGGCCAACTCGTCGGCCACTTTGAGTCCGCCCATTACGCCGGTG : 19157716

      217 : ACCCCTGACCCGTCGACGTCTGCGCAGTCGACGCACTTCCCTTTTCTGGCCGAC :      270
            ||||||||||||||||||||||||||||||||||||||||||||||||||||||
 19157717 : ACCCCTGACCCGTCGACGTCTGCGCAGTCGACGCACTTCCCTTTTCTGGCCGAC : 19157770

      271 : AGCGCAGCCACCGCCAATTCGCTCCTTATGCAGCGACAGTACCACTACCACTTG :      324
            ||||||||||||||||||||||||||||||||||||||||||||||||||||||
 19157771 : AGCGCAGCCACCGCCAATTCGCTCCTTATGCAGCGACAGTACCACTACCACTTG : 19157824

      325 : CTGCTCCAGCAGCAGCAGCAACTGGCCATGGCGCAGCACCAATTGGCGCTGGCT :      378
            ||||||||||||||||||||||||||||||||||||||||||||||||||||||
 19157825 : CTGCTCCAGCAGCAGCAGCAACTGGCCATGGCGCAGCACCAATTGGCGCTGGCT : 19157878

      379 : GCATCAGCGGCAGCGGCTAGTGCGAGTCACCAGCAAACGGACGAGATTGCGCGA :      432
            ||||||||||||||||||||||||||||||||||||||||||||||||||||||
 19157879 : GCATCAGCGGCAGCGGCTAGTGCGAGTCACCAGCAAACGGACGAGATTGCGCGA : 19157932

      433 : TCCTTGAAAATCTTTGCGCAGGTGACGACGGGCGCAGCAG  >>>> Target  :      473
            ||||||||||||||||||||||||||||||||||||||||++          54
 19157933 : TCCTTGAAAATCTTTGCGCAGGTGACGACGGGCGCAGCAGgt............ : 19157975

      474 : Intron 1 >>>>  AAAATGCGGCTGGCTCGATGCAGGATGTGATGCAGGAGT :      511
            3 bp         ++|||||||||||||||||||||||||||||||||||||||
 19157976 : .............agAAAATGCGGCTGGCTCGATGCAGGATGTGATGCAGGAGT : 19158554

      512 : TCGCGACCAATGGCTATGCCAGCGATGATCTCGGTCGCATGTCCTACGGGAGTG :      565
            ||||||||||||||||||||||||||||||||||||||||||||||||||||||
 19158555 : TCGCGACCAATGGCTATGCCAGCGATGATCTCGGTCGCATGTCCTACGGGAGTG : 19158608

      566 : CTCCGCCACAGGTGCAAATGCCACCGCAGCAGCAGCATCAGCAACAGCAGGGGC :      619
            ||||||||||||||||||||||||||||||||||||||||||||||||||||||
 19158609 : CTCCGCCACAGGTGCAAATGCCACCGCAGCAGCAGCATCAGCAACAGCAGGGGC : 19158662

      620 : TGCACCTGCCACTGGGCCGCAATCCTGCCCAGCTGCAGACCAATGGCGGCAACT :      673
            ||||||||||||||||||||||||||||||||||||||||||||||||||||||
 19158663 : TGCACCTGCCACTGGGCCGCAATCCTGCCCAGCTGCAGACCAATGGCGGCAACT : 19158716

      674 : TAATGCCCATTCCACTCGCCACCCACTGGCTGAACAACTACCGGGAGCATCTGA :      727
            ||||||||||||||||||||||||||||||||||||||||||||||||||||||
 19158717 : TAATGCCCATTCCACTCGCCACCCACTGGCTGAACAACTACCGGGAGCATCTGA : 19158770

      728 : ACAACGTGTGGCGAAACATGTCGTATATACCAGCCGCTCCCAATACAATGGGTT :      781
            ||||||||||||||||||||||||||||||||||||||||||||||||||||||
 19158771 : ACAACGTGTGGCGAAACATGTCGTATATACCAGCCGCTCCCAATACAATGGGTT : 19158824

      782 : TGCAGGCCCAAACAGCGGCCACTGTGTCCACCAATCTCGGCGTGGGAATGGGTC :      835
            ||||||||||||||||||||||||||||||||||||||||||||||||||||||
 19158825 : TGCAGGCCCAAACAGCGGCCACTGTGTCCACCAATCTCGGCGTGGGAATGGGTC : 19158878

      836 : TGGGATTGCCCGTGCAGGGCGAACAGCTGCGCGGAGCTTCCAATTCCAGTAACA :      889
            ||||||||||||||||||||||||||||||||||||||||||||||||||||||
 19158879 : TGGGATTGCCCGTGCAGGGCGAACAGCTGCGCGGAGCTTCCAATTCCAGTAACA : 19158932

      890 : ATAATAACAACAACAACAAGGTGTACAAGCGTTACAACAGCAAGGCCAAAGAG  :      943
            |||||||||||||||||||||||||||||||||||||||||||||||||||||+
 19158933 : ATAATAACAACAACAACAAGGTGTACAAGCGTTACAACAGCAAGGCCAAAGAGg : 19158986

      944 :  >>>> Target Intron 2 >>>>  ATCAGCCGCCACTGCGTCTTTTGTGA :      968
            +          73 bp          ++||||||||||||||||||||||||||
 19158987 : t.........................agATCAGCCGCCACTGCGTCTTTTGTGA : 19159084

      969 : GAATAACAACGAACCAGAGGCGGTTATCAATAGCCACTCAGTGCGAGATAACTT :     1022
            ||||||||||||||||||||||||||||||||||||||||||||||||||||||
 19159085 : GAATAACAACGAACCAGAGGCGGTTATCAATAGCCACTCAGTGCGAGATAACTT : 19159138

     1023 : TAACCGAGTGCTGTGCCCCAAACTACGCACCTACGTGTGCCCCATCTGCGGGGC :     1076
            ||||||||||||||||||||||||||||||||||||||||||||||||||||||
 19159139 : TAACCGAGTGCTGTGCCCCAAACTACGCACCTACGTGTGCCCCATCTGCGGGGC : 19159192

     1077 : ATCTGGGGACTCGGCGCACACGATTAAGTACTGCCCCAAGAAGCCGATCATCAC :     1130
            ||||||||||||||||||||||||||||||||||||||||||||||||||||||
 19159193 : ATCTGGGGACTCGGCGCACACGATTAAGTACTGCCCCAAGAAGCCGATCATCAC : 19159246

     1131 : CATGGAGGATGCGATCAAGGCGGAATCGTTCCGCCTAGCCAAGAGCAGTTACTA :     1184
            ||||||||||||||||||||||||||||||||||||||||||||||||||||||
 19159247 : CATGGAGGATGCGATCAAGGCGGAATCGTTCCGCCTAGCCAAGAGCAGTTACTA : 19159300

     1185 : CAAGCAACAGATGAAGGTTTAG :     1206
            ||||||||||||||||||||||
 19159301 : CAAGCAACAGATGAAGGTTTAG : 19159322

vulgar: nos-PA 0 1206 + 3R 19157500 19159322 + 6024 M 472 472 5 0 2 I 0 539 3 0 2 M 470 470 5 0 2 I 0 69 3 0 2 M 264 264
```


（参考）実際に計算してみると時間がかかることがわかるだろう。スピードアップのための１つの案を以下に示す。
1. BLASTでおおざっぱな位置を知る。
2. 1の領域の配列を blastdbcmdで取得する。
3. 2の部分配列に対してexonerateでマッピングする。

例えば、この例では、3R染色体に座乗することがBLASTでわかるので、3Rのみ（もしくはさらにBLASTでヒットした領域近辺のみを抽出）を取得することによって時間短縮をはかることができる。

## ex8-2: map cDNA onto genome using exonerate

キイロショウジョウバエのdoublesex(dsx)遺伝子は性特異的なスプライシングを行う事でよく知られている。以下の２つのトランスクリプトをゲノムにマッピングし、エクソン／イントロン構造を比較せよ。

* file: query: dsx_NM_169202.1.fasta -- male type
* file: query: dsx_NM_001300291.1.fasta -- female type
* file: db: dmel-all-chromosome-r6.13.fasta
* program: exonerate

```
exonerate --model est2genome --bestn 1 --showtargetgff yes  dsx_NM_169202.1.fasta dmel-all-chromosome-r6.13.fasta
exonerate --model est2genome --bestn 1 --showtargetgff yes  ddsx_NM_001300291.1.fasta dmel-all-chromosome-r6.13.fasta
```

## ex8-3: map protein onto genome using exonerate

Intron/exon構造を考慮してtranscriptをゲノムにマッピングする。（BLASTでは不可能なdonor/acceptor siteのGU/AGルールを考慮するマッピングソフトウェアが必要）

Exonerate を使う

キイロショウジョウバエのnos遺伝子のタンパク質の配列が手元にある。ゲノムにマッピングせよ。

* file: query: Dmel_nos-PA.pep.fasta
* file: db: dmel-all-chromosome-r6.13.fasta
* program: exonerate

[Dmel_nos-PA.pep.fasta](https://github.com/nibb-gitc/gitc2017-blast/blob/master/tmp/Dmel_nos-PA.pep.fasta) の配列は[こちら](https://github.com/nibb-gitc/gitc2017-blast/blob/master/tmp/Dmel_nos-PA.pep.fasta)



```
exonerate --model protein2genome --bestn 1 Dmel_nos-PA.pep.fasta dmel-all-chromosome-r6.13.fasta
```
modelオプションで protein2genome を指定するのがポイント。

queryはex8-1のORFを翻訳したものであるから、mapping結果はex8-1と同一のexon/intron構造を反映したものになっているはずである。確認してみよう。

Result
```
C4 Alignment:
------------
         Query: nos-PA type=CDS; loc=3R:join(19157501..19157972,19158516..19158985,19159059..19159322); name=nos-RA; dbxref=FlyBase:FBpp0083146,FlyBase_Annotation_IDs:CG5637-PA,REFSEQ:NP_476658,GB_protein:AAF55641,UniProt/Swiss-Prot:P25724,FlyMine:FBpp0083146,modMine:FBpp0083146; MD5=7d39eb2e0e327b4742a7a90398f86fca; length=1206; parent=FBgn0002962,FBtr0083732; release=r6.13; species=Dmel;
        Target: 3R type=golden_path_region; loc=3R:1..32079331; ID=3R; dbxref=GB:AE014297,GB:AE014297,REFSEQ:NT_033777; MD5=420540d26d86fbf14185d2f2d68af9c4; length=32079331; release=r6.13; species=Dmel;
         Model: protein2genome:local
     Raw score: 2081
   Query range: 0 -> 402
  Target range: 19157500 -> 19159322

        1 : MetPheArgSerAsnLeuGluGlySerGlyAlaAlaAlaValGlyValAlaAsn :       18
            ||||||||||||||||||||||||||||||||||||||||||||||||||||||
            MetPheArgSerAsnLeuGluGlySerGlyAlaAlaAlaValGlyValAlaAsn
 19157501 : ATGTTCCGCAGCAACTTGGAGGGCAGTGGCGCAGCAGCAGTAGGTGTTGCAAAT : 19157552

       19 : ProProSerLeuAlaGlnSerGlyLysIlePheGlnLeuGlnAspAsnPheSer :       36
            ||||||||||||||||||||||||||||||||||||||||||||||||||||||
            ProProSerLeuAlaGlnSerGlyLysIlePheGlnLeuGlnAspAsnPheSer
 19157553 : CCCCCCTCGTTGGCTCAGTCTGGAAAGATTTTCCAATTGCAGGATAACTTTTCT : 19157606

       37 : AlaPheHisAlaArgGlyGlyLeuAsnIleLeuGlyLeuGlnAspMetTyrLeu :       54
            ||||||||||||||||||||||||||||||||||||||||||||||||||||||
            AlaPheHisAlaArgGlyGlyLeuAsnIleLeuGlyLeuGlnAspMetTyrLeu
 19157607 : GCTTTTCACGCCAGAGGAGGGCTCAACATTCTGGGCCTGCAGGACATGTATTTG : 19157660

       55 : AspThrSerGlyAlaAsnSerSerAlaThrLeuSerProProIleThrProVal :       72
            ||||||||||||||||||||||||||||||||||||||||||||||||||||||
            AspThrSerGlyAlaAsnSerSerAlaThrLeuSerProProIleThrProVal
 19157661 : GATACCAGTGGGGCCAACTCGTCGGCCACTTTGAGTCCGCCCATTACGCCGGTG : 19157714

       73 : ThrProAspProSerThrSerAlaGlnSerThrHisPheProPheLeuAlaAsp :       90
            ||||||||||||||||||||||||||||||||||||||||||||||||||||||
            ThrProAspProSerThrSerAlaGlnSerThrHisPheProPheLeuAlaAsp
 19157715 : ACCCCTGACCCGTCGACGTCTGCGCAGTCGACGCACTTCCCTTTTCTGGCCGAC : 19157768

       91 : SerAlaAlaThrAlaAsnSerLeuLeuMetGlnArgGlnTyrHisTyrHisLeu :      108
            ||||||||||||||||||||||||||||||||||||||||||||||||||||||
            SerAlaAlaThrAlaAsnSerLeuLeuMetGlnArgGlnTyrHisTyrHisLeu
 19157769 : AGCGCAGCCACCGCCAATTCGCTCCTTATGCAGCGACAGTACCACTACCACTTG : 19157822

      109 : LeuLeuGlnGlnGlnGlnGlnLeuAlaMetAlaGlnHisGlnLeuAlaLeuAla :      126
            ||||||||||||||||||||||||||||||||||||||||||||||||||||||
            LeuLeuGlnGlnGlnGlnGlnLeuAlaMetAlaGlnHisGlnLeuAlaLeuAla
 19157823 : CTGCTCCAGCAGCAGCAGCAACTGGCCATGGCGCAGCACCAATTGGCGCTGGCT : 19157876

      127 : AlaSerAlaAlaAlaAlaSerAlaSerHisGlnGlnThrAspGluIleAlaArg :      144
            ||||||||||||||||||||||||||||||||||||||||||||||||||||||
            AlaSerAlaAlaAlaAlaSerAlaSerHisGlnGlnThrAspGluIleAlaArg
 19157877 : GCATCAGCGGCAGCGGCTAGTGCGAGTCACCAGCAAACGGACGAGATTGCGCGA : 19157930

      145 : SerLeuLysIlePheAlaGlnValThrThrGlyAlaAla{G}  >>>> Targe :      158
            |||||||||||||||||||||||||||||||||||||||{|}
            SerLeuLysIlePheAlaGlnValThrThrGlyAlaAla{G}++
 19157931 : TCCTTGAAAATCTTTGCGCAGGTGACGACGGGCGCAGCA{G}gt.......... : 19157975

      159 : t Intron 1 >>>>  {lu}AsnAlaAlaGlySerMetGlnAspValMetGln :      169
            543 bp           {||}|||||||||||||||||||||||||||||||||
                           ++{lu}AsnAlaAlaGlySerMetGlnAspValMetGln
 19157976 : ...............ag{AA}AATGCGGCTGGCTCGATGCAGGATGTGATGCAG : 19158548

      170 : GluPheAlaThrAsnGlyTyrAlaSerAspAspLeuGlyArgMetSerTyrGly :      187
            ||||||||||||||||||||||||||||||||||||||||||||||||||||||
            GluPheAlaThrAsnGlyTyrAlaSerAspAspLeuGlyArgMetSerTyrGly
 19158549 : GAGTTCGCGACCAATGGCTATGCCAGCGATGATCTCGGTCGCATGTCCTACGGG : 19158602

      188 : SerAlaProProGlnValGlnMetProProGlnGlnGlnHisGlnGlnGlnGln :      205
            ||||||||||||||||||||||||||||||||||||||||||||||||||||||
            SerAlaProProGlnValGlnMetProProGlnGlnGlnHisGlnGlnGlnGln
 19158603 : AGTGCTCCGCCACAGGTGCAAATGCCACCGCAGCAGCAGCATCAGCAACAGCAG : 19158656

      206 : GlyLeuHisLeuProLeuGlyArgAsnProAlaGlnLeuGlnThrAsnGlyGly :      223
            ||||||||||||||||||||||||||||||||||||||||||||||||||||||
            GlyLeuHisLeuProLeuGlyArgAsnProAlaGlnLeuGlnThrAsnGlyGly
 19158657 : GGGCTGCACCTGCCACTGGGCCGCAATCCTGCCCAGCTGCAGACCAATGGCGGC : 19158710

      224 : AsnLeuMetProIleProLeuAlaThrHisTrpLeuAsnAsnTyrArgGluHis :      241
            ||||||||||||||||||||||||||||||||||||||||||||||||||||||
            AsnLeuMetProIleProLeuAlaThrHisTrpLeuAsnAsnTyrArgGluHis
 19158711 : AACTTAATGCCCATTCCACTCGCCACCCACTGGCTGAACAACTACCGGGAGCAT : 19158764

      242 : LeuAsnAsnValTrpArgAsnMetSerTyrIleProAlaAlaProAsnThrMet :      259
            ||||||||||||||||||||||||||||||||||||||||||||||||||||||
            LeuAsnAsnValTrpArgAsnMetSerTyrIleProAlaAlaProAsnThrMet
 19158765 : CTGAACAACGTGTGGCGAAACATGTCGTATATACCAGCCGCTCCCAATACAATG : 19158818

      260 : GlyLeuGlnAlaGlnThrAlaAlaThrValSerThrAsnLeuGlyValGlyMet :      277
            ||||||||||||||||||||||||||||||||||||||||||||||||||||||
            GlyLeuGlnAlaGlnThrAlaAlaThrValSerThrAsnLeuGlyValGlyMet
 19158819 : GGTTTGCAGGCCCAAACAGCGGCCACTGTGTCCACCAATCTCGGCGTGGGAATG : 19158872

      278 : GlyLeuGlyLeuProValGlnGlyGluGlnLeuArgGlyAlaSerAsnSerSer :      295
            ||||||||||||||||||||||||||||||||||||||||||||||||||||||
            GlyLeuGlyLeuProValGlnGlyGluGlnLeuArgGlyAlaSerAsnSerSer
 19158873 : GGTCTGGGATTGCCCGTGCAGGGCGAACAGCTGCGCGGAGCTTCCAATTCCAGT : 19158926

      296 : AsnAsnAsnAsnAsnAsnAsnLysValTyrLysArgTyrAsnSerLysAlaLys :      313
            ||||||||||||||||||||||||||||||||||||||||||||||||||||||
            AsnAsnAsnAsnAsnAsnAsnLysValTyrLysArgTyrAsnSerLysAlaLys
 19158927 : AACAATAATAACAACAACAACAAGGTGTACAAGCGTTACAACAGCAAGGCCAAA : 19158980

      314 : Glu  >>>> Target Intron 2 >>>>  IleSerArgHisCysValPheC :      322
            |||            73 bp            ||||||||||||||||||||||
            Glu++                         ++IleSerArgHisCysValPheC
 19158981 : GAGgt.........................agATCAGCCGCCACTGCGTCTTTT : 19159080

      323 : ysGluAsnAsnAsnGluProGluAlaValIleAsnSerHisSerValArgAspA :      340
            ||||||||||||||||||||||||||||||||||||||||||||||||||||||
            ysGluAsnAsnAsnGluProGluAlaValIleAsnSerHisSerValArgAspA
 19159081 : GTGAGAATAACAACGAACCAGAGGCGGTTATCAATAGCCACTCAGTGCGAGATA : 19159134

      341 : snPheAsnArgValLeuCysProLysLeuArgThrTyrValCysProIleCysG :      358
            ||||||||||||||||||||||||||||||||||||||||||||||||||||||
            snPheAsnArgValLeuCysProLysLeuArgThrTyrValCysProIleCysG
 19159135 : ACTTTAACCGAGTGCTGTGCCCCAAACTACGCACCTACGTGTGCCCCATCTGCG : 19159188

      359 : lyAlaSerGlyAspSerAlaHisThrIleLysTyrCysProLysLysProIleI :      376
            ||||||||||||||||||||||||||||||||||||||||||||||||||||||
            lyAlaSerGlyAspSerAlaHisThrIleLysTyrCysProLysLysProIleI
 19159189 : GGGCATCTGGGGACTCGGCGCACACGATTAAGTACTGCCCCAAGAAGCCGATCA : 19159242

      377 : leThrMetGluAspAlaIleLysAlaGluSerPheArgLeuAlaLysSerSerT :      394
            ||||||||||||||||||||||||||||||||||||||||||||||||||||||
            leThrMetGluAspAlaIleLysAlaGluSerPheArgLeuAlaLysSerSerT
 19159243 : TCACCATGGAGGATGCGATCAAGGCGGAATCGTTCCGCCTAGCCAAGAGCAGTT : 19159296

      395 : yrTyrLysGlnGlnMetLysVal*** :      402
            ||||||||||||||||||||||||||
            yrTyrLysGlnGlnMetLysVal***
 19159297 : ACTACAAGCAACAGATGAAGGTTTAG : 19159322

vulgar: nos-PA 0 402 . 3R 19157500 19159322 + 2081 M 157 471 S 0 1 5 0 2 I 0 539 3 0 2 S 1 2 M 156 468 5 0 2 I 0 69 3 0 2 M 88 264
-- completed exonerate analysis
```

## ex8-4 map protein onto genome (cross-species)

新規にゲノムを決定した後、遺伝子モデルを構築する必要がある。近縁種の遺伝子モデルをマッピングすることは遺伝子モデリングに大変有用である。
ここでは、仮にDrosophila属のゲノムを決定したとし、nos遺伝子を同定するために、D. melanogasterのタンパク質配列をゲノム（scaffold）にマッピングする。

* file: query: Dmel_nos-PA.pep.fasta
* file: genome: dvir_genome_scaffold_13047.fasta (簡単のためあらかじめヒットを確認してあるscaffoldを1本だけ選んである)

```
exonerate --model protein2genome --bestn 1 Dmel_nos-PA.pep.fasta  dvir_genome_scaffold_13047.fasta
```

cross-species の比較の場合、保存性の低い部分は当然アラインされない。その点を確認せよ。

## ex8-5 InterProScan

ScATGgenes.aa.fasta　には、13の酵母オートファジータンパク質のアミノ酸配列が含まれている。これらのタンパク質にどのようなプロテインモチーフが含まれているかInterProScanで調べる。モチーフに基づいてGeneOntology term も付す。

* file: query: ScATGgenes.aa.fasta
* program: InterProScan (on bias5 server, not Mac)
* database: Pfam

(bias5で実行)

```
interproscan.sh -i ScATGgenes.aa.fasta -f TSV,html --goterms --pathways --appl Pfam
```

Inspect the results.

* ScATGgenes.aa.fasta.tsv
* ScATGgenes.aa.fasta.html.tar.gz => bias5からMacに転送後、解凍。Webブラウザで内容確認。