# Exercise 6

## ex6-1: retrieve single entry

mouse_proteins.pep.fasta から IDがQ9CPX6の配列を取得し FASTA formatで表示しなさい。

```
$makeblastdb -in mouse_proteins.pep.fasta -dbtype prot -parse_seqids
# 一度作成すればよい。すでにformat済みであれば不要。

$blastdbcmd -db mouse_proteins.pep.fasta -entry Q9CPX6
```

## ex6-2: retrieve single entry

問題：`dmel-all-translation-r6.13.fasta` は、FlyBaseから取得したショウジョウバエの全タンパク質のアミノ酸配列のfastaファイルである。ホメオボックス転写因子であるUbxの配列を取得しなさい。

* file: dmel-all-translation-r6.13.fasta

ヒント

dmel-all-translation-r6.13.fasta　の各エントリーのIDは

```
>FBpp0401445 type=protein; loc=2L:join(15068406..15068429,15068483..15068870,15072338..15072627,15072687..15073430,15073489..15073702,15073767..
15074038,15074110..15074163); ID=FBpp0401445; name=vas-PA; parent=FBgn0283442,FBtr0445185;dbxref=FlyBase:FBpp0401445, 
FlyBase_Annotation_IDs:CG46283-PA,REFSEQ:NP_723899,GB_protein:AAF53438,UniProt/Swiss-Prot:P09052; MD5=4d8f61b2fd2fae
122b043b6d6b827996; length=661; release=r6.13; species=Dmel;
```
のようになっており、IDはFBpp＋数字のフォーマットになっており、単純に Ubx をキーにして、配列を取得する事はできなさそうである。(lessなどで自ら確認せよ)。 ただ、fastaのdefinition line に様々なデータベースのID, name, accession number 情報が含まれてあり、name= のフォーマットで遺伝子名情報が記述されているようである。そこでdefinition lineの情報を使って、UbxのFBpp IDを明らかにし、それをキーにUbxの配列を取得せよ。

```
$ grep -i Ubx  dmel-all-translation-r6.13.fasta
```
Ubx の文字列を含む行が6行みつかるはず。（スプライシングバリアント）。今回はUbx-PAの配列を取得する。（複数まとめて取得する方法はex6-2,3を参照のこと）。Ubx-PAのIDはFBpp0082793であることがわかったので、

```sh
$ makeblastdb -in dmel-all-translation-r6.13.fasta -dbtype prot -parse_seqids
#(１回だけやればよい。すでにBLASTDBができている場合は不要)

$ blastdbcmd -db dmel-all-translation-r6.13.fasta -entry FBpp0082793

#(output)
>FBpp0082793 type=protein; loc=3R:complement(join(16732698..16733463,16725256..16725306,16710562..16710612,16658772..16659073)); ID=FBpp0082793; name=Ubx-PA; parent=FBgn0003944,FBtr0083347; dbxref=FlyBase:FBpp0082793,FlyBase_Annotation_IDs:CG10388-PA,GB_protein:AAF55355.2,REFSEQ:NP_536752,GB_protein:AAF55355,FlyMine:FBpp0082793,modMine:FBpp0082793; MD5=145e6a371f77858d4b0e355a9fc9a9bb; length=389; release=r6.13; species=Dmel;
MNSYFEQASGFYGHPHQATGMAMGSGGHHDQTASAAAAAYRGFPLSLGMSPYANHHLQRTTQDSPYDASITAACNKIYGD
GAGAYKQDCLNIKADAVNGYKDIWNTGGSNGGGGGGGGGGGGGAGGTGGAGNANGGNAANANGQNNPAGGMPVRPSACTP
DSRVGGYLDTSGGSPVSHRGGSAGGNVSVSGGNGNAGGVQSGVGVAGAGTAWNANCTISGAAAQTAAASSLHQASNHTFY
PWMAIAGECPEDPTKSKIRSDLTQYGGISTDMGKRYSESLAGSLLPDWLGTNGLRRRGRQTYTRYQTLELEKEFHTNHYL
TRRRRIEMAHALCLTERQIKIWFQNRRMKLKKEIQAIKELNEQEKQAQAQKAAAAAAAAAAVQGGHLDQ
```

## ex6-3: retrieve multiple entries

問題：mouse_proteins.pep.fasta から山中ファクター4転写因子 Oct4 (Pou5f1), Sox2, cMyc, Klf4 の配列を取得せよ。それぞれのIDは以下の通り。

* File: mouse_proteins.pep.fasta
* Id information
  * Oct4: G3UZG9_MOUSE, 
  * Sox2: SOX2_MOUSE, 
  * cMyc: MYC_MOUSE, 
  * Klf4: KLF4_MOUSE

解答例

Build blast db

```
$makeblastdb -in mouse_proteins.pep.fasta -dbtype prot -parse_seqids
#(１回だけでよい)
```
Retrieve sequence: method-1 -- -entry オプションの引数にIDをカンマ区切りで羅列する(spaces not allowed）

```
$blastdbcmd -entry G3UZG9_MOUSE,SOX2_MOUSE,MYC_MOUSE,KLF4_MOUSE -db mouse_proteins.pep.fasta
```

Retrieve sequence: method-2 -- 取得したいIDリストをファイルに保存。-entry_batch オプションの引数にそのファイル名を与える

idlist.txt ファイルを作製し、以下を記入し保存。
```
G3UZG9_MOUSE
SOX2_MOUSE
MYC_MOUSE
KLF4_MOUSE
```
```
$blastdbcmd -entry_batch idlist.txt -db mouse_proteins.pep.fasta
```


## ex6-4: retrieve multiple entries

ex1-2のデータを使う。ex1-2 Q1では酵母のオートファジー遺伝子をもとに、線虫の遺伝子をオートファジーオーソログを同定した。これらの線虫のオートファジー遺伝子の配列を取得せよ

Ortholog identification

```
$makeblastdb -in Cele.T00019.pep  -dbtype prot -parse_seqids
$blastp -query ../data_pre/ScATGgenes.aa.fasta -db Cele.T00019.pep -outfmt 6 -max_target_seqs 1 > ScATGgenes.vs.Cele.besthit.blast.fmt6

#=> output [ScATGgenes.vs.Cele.besthit.blast.fmt6]
sce:YGL180W	cel:CELE_Y60A3A.1	35.24	332	161	9	24	351	9	290	6e-46	 177
sce:YNR007C	cel:CELE_Y55F3AM.4	34.57	324	162	6	2	306	8	300	5e-42	 149
sce:YNL223W	cel:CELE_Y87G2A.3	28.52	298	148	10	68	333	60	324	2e-25	 108
sce:YPL149W	cel:CELE_Y71G12B.12	20.81	298	188	12	3	282	4	271	0.008	36.6
sce:YHR171W	cel:CELE_M7.5	36.72	640	352	12	13	611	7	634	4e-128	 395
sce:YBL078C	cel:CELE_C32D5.9	53.45	116	54	0	1	116	1	116	2e-41	 135
sce:YLL042C	cel:CELE_D2085.2	23.47	98	67	3	64	157	51	144	0.16	30.8
sce:YPR049C	cel:CELE_W02B8.2	24.38	201	113	8	702	886	369	546	0.76	33.1
sce:YBR217W	cel:CELE_B0336.8	23.02	126	81	4	68	186	2	118	0.005	34.7
sce:YBR128C	cel:CELE_K12F2.1	23.93	117	78	2	36	144	1293	1406	0.62	31.6
sce:YMR159C	cel:CELE_F11H8.4	37.78	45	18	1	49	83	865	909	0.36	30.4
sce:YLR423C	cel:CELE_Y48B6A.6	35.59	59	38	0	228	286	593	651	0.005	38.5
```

Create ID list file

マニュアルでコピペしても良いが、ヒューマンエラーを防ぐために、コマンドを使って生成したほうが良い。線虫のIDは2列目なので、

```
$cut -f 2 ScATGgenes.vs.Cele.besthit.blast.fmt6 > Cele_idlist.txt
```
```
blastdbcmd -entry_batch Cele_idlist.txt -db Cele.T00019.pep > Cele_ATGgenes.pep.fasta
```

## ex6-5: retrieve a partial sequence

問題：buchnera.genome.fasta　はバクテリアBuchnera aphidicola の全ゲノム配列である。dnaK遺伝子のORFはマイナス鎖の162206-164119にコードされている事がわかっている。この領域の配列を取得せよ。
```
$makeblastdb -in buchnera.genome.fasta  -dbtype nucl -parse_seqids
$blastdbcmd -db buchnera.genome.fasta -entry buc -range 162206-164119 -strand minus
```
開始コドン、終止コドンを確認せよ。

注）rangeの座標指定は、1-based offset（1塩基目を1と数える）。


## ex6-6: retrieve a partial sequence

問題：ex6-2で取得した Ubx-PA 遺伝子の第1エクソンの塩基配列を取得しなさい。

Ubx-PAのfasta fileのdefinitiona line を見ると、location情報が以下のように記されている。
```
loc=3R:complement(join(16732698..16733463,16725256..16725306,16710562..16710612,16658772..16659073))
```
これはGenbankフォーマットでLocationを記すフォーマットである。3R染色体に乗っている。complementは相補鎖、jointは複数の塩基のregionを切り出してつなげることを意味する。この場合、complement = minus鎖であること、第1エクソンは、最も座標の大きい　16732698..16733463　であることがわかる。

```
$blastdbcmd -db dmel-all-chromosome-r6.13.fasta -entry 3R -range 16732698-16733463 -strand minus
```

## ex6-7: description 情報の取得

BLASTのformat6/7の標準的な出力テーブルには、ヒットした遺伝子のIDのみが記録され、遺伝子名などのdescriptionの情報がなくて不便な事がある。blastdbcmdを使ってblastdbからdescription情報を引っ張ってくることができる。 

問題：mouse_proteins.pep.fasta から「Q9CPX6」のdescriptionを取得せよ。

```bash
$blastdbcmd -db mouse_proteins.pep.fasta -entry Q9CPX6 -outfmt "%t"

# => output
Ubiquitin-like-conjugating enzyme ATG3 OS=Mus musculus GN=Atg3 PE=1 SV=1

```
-outfmt オプションは柔軟に書式をアレンジできる。どのような情報が取得できるかは-helpで確認できる。

```
-outfmt <String>
   Output format, where the available format specifiers are:
   		%f means sequence in FASTA format
   		%s means sequence data (without defline)
   		%a means accession
   		%g means gi
   		%o means ordinal id (OID)
   		%i means sequence id
   		%t means sequence title
   		%l means sequence length
   		%h means sequence hash value
   		%T means taxid
   		%X means leaf-node taxids
   		%e means membership integer
   		%L means common taxonomic name
   		%C means common taxonomic names for leaf-node taxids
   		%S means scientific name
   		%N means scientific names for leaf-node taxids
   		%B means BLAST name
   		%K means taxonomic super kingdom
   		%P means PIG
   		%m means sequence masking data.
   		   Masking data will be displayed as a series of 'N-M' values
   		   separated by ';' or the word 'none' if none are available.
   	If '%f' is specified, all other format specifiers are ignored.
   	For every format except '%f', each line of output will correspond
   	to a sequence.
   Default = `%f'
```
例えば、IDもあわせて取得しセミコロンで区切って表示する場合は以下のようにする。
```
$blastdbcmd -db mouse_proteins.pep.fasta -entry Q9CPX6 -outfmt "%i; %t"
```
(セミコロンでなく、タブ区切りで出力したい場合は、ctrl+v のあとに「tab」を入力する)

## ex6-8: description 情報の取得

問題：ex6-4 で得られた線虫のオートファジー遺伝子すべてのblast結果「ScATGgenes.vs.Cele.besthit.blast.fmt6」について、description 情報を取得し、最後の列に加えたタブ区切りテキストを生成せよ。

ruby scriptの例
[blast6_add_definition.rb] (script dirにも置いてある)
```ruby
inputf = ARGV[0] # blast6 standard format
blastdb = ARGV[1] # blastdb

File.open(inputf).each do |line|
  ary = line.chomp.split(/\t/)
  sid = ary[1]
  cmd = %Q{blastdbcmd -entry #{sid} -db #{blastdb} -outfmt "%t" }
  res = nil
  IO.popen(cmd){|io| res = io.read}
  defi = res.chomp.strip
  puts [ary, defi].flatten.join("\t")
end
```

```sh
ruby blast6_add_definition.rb ScATGgenes.vs.Cele.besthit.blast.fmt6 Cele.T00019.pep

# => (output)
sce:YGL180W	cel:CELE_Y60A3A.1	35.24	332	161	9	24	351	9	290	6e-46	 177	unc-51; Serine/threonine-protein kinase unc-51
sce:YNR007C	cel:CELE_Y55F3AM.4	34.57	324	162	6	2	306	8	300	5e-42	 149	atg-3; Autophagy-related protein 3
sce:YNL223W	cel:CELE_Y87G2A.3	28.52	298	148	10	68	333	60	324	2e-25	 108	atg-4.1; AuTophaGy (yeast Atg homolog)
sce:YPL149W	cel:CELE_Y71G12B.12	20.81	298	188	12	3	282	4	271	0.008	36.6	atg-5; Autophagy protein 5
sce:YHR171W	cel:CELE_M7.5	36.72	640	352	12	13	611	7	634	4e-128	 395	atg-7; AuTophaGy (yeast Atg homolog)
sce:YBL078C	cel:CELE_C32D5.9	53.45	116	54	0	1	116	1	116	2e-41	 135	lgg-1; Protein lgg-1
sce:YLL042C	cel:CELE_D2085.2	23.47	98	67	3	64	157	51	144	0.16	30.8	atg-10; AuTophaGy (yeast Atg homolog)
sce:YPR049C	cel:CELE_W02B8.2	24.38	201	113	8	702	886	369	546	0.76	33.1	W02B8.2; Uncharacterized protein
sce:YBR217W	cel:CELE_B0336.8	23.02	126	81	4	68	186	2	118	0.005	34.7	lgg-3; Ubiquitin-like protein ATG12
sce:YBR128C	cel:CELE_K12F2.1	23.93	117	78	2	36	144	1293	1406	0.62	31.6	myo-3; Myosin-3
sce:YMR159C	cel:CELE_F11H8.4	37.78	45	18	1	49	83	865	909	0.36	30.4	cyk-1; CYtoKinesis defect
sce:YLR423C	cel:CELE_Y48B6A.6	35.59	59	38	0	228	286	593	651	0.005	38.5	efhd-1; EF HanD calcium binding protein
```

## ex6-9: NCBI BLAST DBからのdescription 情報の取得

NCBI純正のBLASTデータベース(nr, ntなど)であれば、taxonomy 情報も取得できる。

問題：Quick startのBLAST検索でトップヒットだった、「Q9CPX6」のtaxonomy情報を取得する。（Q9CPX6はNCBI nrに含まれる）

### Setup nr/nt database and taxonomy

（基生研のbias5をはじめ共用計算機にはサーバー側で1-3の設定が完了している事が多いので、通常ユーザーがこの作業をする必要はない。）

1. NCBIのFTPサイト (ftp://ftp.ncbi.nlm.nih.gov/blast/db/) からpre-formated nr（もしくはnt）DBの圧縮ファイルをダウンロードし解凍する。
2. 同じくNCBIのFTPサイトから、taxdb.tar.gzをダウンロードし解凍する。nr (or nt)と同じディレクトリに保存。
3. [optional] 環境変数 BLASTDB に上記ディレクトリを指定する。

### Retrieve taxonomy information

```sh
$blastdbcmd -db nr -entry Q9CPX6 -outfmt "%i; %T; %S; %L; %K" -target_only

#=>output
Q9CPX6.1; 10090; Mus musculus; house mouse; Eukaryota
```