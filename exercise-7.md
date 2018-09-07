# 実習: 双方向ベストヒットによるオーソログ解析

ex3, ex4で用いた ~/work_IU/sce-spo.blast を用いる。

1) 総当たりの検索結果を、bit-score の大きい順にソートする。

       % sort –k 12,12nr sce-spo.blast > sce-spo.blast.sorted

2) 双方向ベストヒットをとる。スクリプトは~/scripts/IU/bbh.plを参照。

       % bbh.pl sce-spo.blast.sorted > sce-spo.bbh

双方向ベストヒットをとる（条件を緩めたバージョン）。スクリプトは~/scripts/IU/bbh2.plを参照。

       % bbh2.pl sce-spo.blast.sorted >sce-spo.bbh2

3) sce-spo.bbh2の結果をクラスタリングする。スクリプトは~/scripts/IU/slink.plを参照。

       % slink.pl sce-spo.bbh2 > sce-spo.oclust

4) fastaファイルからタイトル行を抜き出し、これを用いてadd_title.plでタイトルをつける。ただし、\<tab\>はタブキーを押す。

        % grep –h ‘^>’ sce.fas spo.fas | sed ‘s/^>//’ | sed ‘s/ /<tab>/’ > sce-spo.tit
        % add_title.pl sce-spo.oclust sce-spo.tit > sce-spo.oclust_title

# 補足演習
## 補足演習1

ここでで行った総当たりのホモロジー検索やクラスタリングの手順は、クエリとデータベースに同じ配列セットを指定することにより、ゲノム内のホモログであるパラログの解析を行うのにも使える。クエリとデータベースにsceを指定して、出芽酵母ゲノムにおけるパラログのクラスタリングを行ってみよう。ただし、この場合単連結クラスタリングでクラスタリングすると、相同性があるとは言えない配列がつながった巨大なクラスターができる危険性がより大きくなる。そこで、E-valueの閾値を10<sup>-10</sup>とより厳しくし、クエリ、サブジェクトともに、アライメントカバレッジが60%以上という条件をつけて結果をフィルタリングしてからクラスタリングすることにする。

1) ex3と同様の手順でsce.fasをクエリとデータベースに指定したblastp検索を行え。ただし、カバレッジを計算するために、-outfmt 6のオプション指定において、通常の出力(std)に加えて、クエリの長さ(qlen)およびサブジェクトの長さ(slen)を合わせて出力せよ。また、実行時のE-valueの閾値は実習1と同じ0.001とせよ。
2) 出力結果から、e-valueが10<sup>-10</sup>以下で、クエリカバレッジ (q_end – q_start + 1) / qlenおよびサブジェクトカバレッジ(s_end – s_start + 1) / slen が0.6以上という条件を満たす結果のみを抽出せよ。ex4でも用いたfilter_blastスクリプトをテンプレートとしたスクリプトとして作成せよ。
3) 抽出した結果に対して、本実習の3), 4)の手順を行い、クラスタリングを実行せよ。

## 補足演習2
ゲノムのデータはNCBIのウェブページ(http://www.ncbi.nlm.nih.gov) からダウンロードできる。トップページからプルダウンメニューでデータベースに”Genome”を指定して、キーワードに生物種名を指定してゲノムデータを検索し、表示されたページの上方の枠内にあるDownload sequences in FASTA format の(genome/transcript/protein)のリンクをクリックすることによってそれぞれの配列がダウンロードできる。興味のある生物2種のタンパク質配列をダウンロードして、実習1,2の手順によってオーソログ解析を行ってみよう。その際、テキストの実習でも行ったように、配布されたファイルのエントリ名に適当な生物種名のコードを付加した上で解析するとよい。以下は、<i>S. cerevisiae</i>のタンパク質配列の各エントリー名にsce:という生物種コードを付加し、sce.fasという名前で保存する例である。

       % sed 's/^>/>sce:/' GCF_000146045.2_R64_protein.faa > sce.fas

## 補足演習3

既存のオーソロジー推定プログラムを使って解析を行う例として、DomClustによるオーソログ解析を行ってみよう。多くのオーソロジー推定プログラムでは、in-paralogの関係を正しく扱うため、ゲノム間のホモロジー検索だけでなくゲノム内のホモロジー検索結果も使う。これを1度に行うには、対象とするゲノムデータをすべて連結した配列ファイルを作って、それをクエリとデータベースに指定してホモロジー検索を行えばよい。

1) sce.fasとspo.fasを連結してsce+spo.fasという配列ファイルを作成し、クエリとデータベースともにこのデータを指定してblastpによる検索を行え。E-valueの閾値は0.001とする。この結果をsce+spo.blastというファイルに格納せよ。
2) DomClustのホームページ (http://mbgd.genome.ad.jp/domclust/ ) からdomclust.tgzのリンクをクリックしてプログラムをダウンロードし、解凍してコンパイルする。

        % tar xvfz domclust.tgz
        % cd domclust
        % make

DomClust用の入力ファイルを作成するスクリプトがディレクトリbuild_inputの下にあるので、そこに移動し、配列ファイルsce+spo.fasとBLAST結果sce+spo.blastをこのディレクトリの下にコピーする。ただし、sce+spo.fasは拡張子なしのsce+spo に名前を変更する。その上で

        % make NAME=sce+spo clustering

を実行すると、BLAST結果と配列ファイルとから入力ファイルが作成されて、DomClustが実行される。実行結果は、sce+spo.clustuot （オーソログクラスタリングの結果）およびsce+spo.clusttree（クラスタリングツリー）というファイルに格納される。

        Cluster 29 [4]
        spo:NP_588101.1 1       535     peroxin Pex32 (predicted) [Schizosaccharomyces pombe 972h-]
        sce:NP_009727.3 1       413     Pex32p [Saccharomyces cerevisiae S288c]
        sce:NP_011518.1 1       462     peroxisome biogenesis protein [Saccharomyces cerevisiae S288c]
        sce:NP_013428.1 1       523     peroxisome biogenesis protein [Saccharomyces cerevisiae S288c]
        ===============
        Cluster 30 [2]
        sce:NP_010638.3(1)      1       490     Sbe2p [Saccharomyces cerevisiae S288c]
        sce:NP_011971.1(1)      1       480     Sbe22p [Saccharomyces cerevisiae S288c]
        ===============
        Cluster 31 [3]
        sce:NP_010638.3(2)      491     864     Sbe2p [Saccharomyces cerevisiae S288c]
        sce:NP_011971.1(2)      481     852     Sbe22p [Saccharomyces cerevisiae S288c]
        spo:NP_594541.1(1)      1       175     GTPase activating protein (predicted) [Schizosaccharomyces pombe 972h-]


DomClustでは、１つの配列を複数のドメインに分割して対応づけることがあり、その場合は配列名の後に(1),(2)のようにN末端から順に番号が付与される。その後に、ドメインの開始位置と終了位置の情報がその後に記載されている。また、対応するオーソログがない遺伝子については、ゲノム内パラログのグループ、もしくは単独のグループとして出力されているが、これはdomclustに-ne1オプションをつけているためである。


## 補足演習1　解答

1. ex3 の補足演習を行っていれば、sce に対するインデックスはすでに作成済み。行っていなければ、以下で作成する。

       % makeblastdb -in sce.fas -out sce -dbtype prot -parse_seqids

    BLAST検索を、ローカルの計算機で直接実行する場合は以下を実行する（スレッドは4つを指定）。-outfmtの指定のしかたに注意。

       % blastp –db sce –query sce.fas –outfmt “6 std qlen slen” –evalue 0.001 –num_threads 4 > sce-sce.blast

    クラスタ計算機で配列を分割して実行する場合、すでにex3でsplit_seq.plを実行して配列ファイルsce.fasの分割は終わっている。データベースや出力ディレクトリ、および検索オプションを変更するため、qsub用のバッチファイル(qsub_blast.sh)を編集して、変数設定の部分を以下のように修正する。バッチファイルは別名qsub_blast_sce-sce.shとして保存する。

       DB=sce
       SEQDIR=query_sce
       OUTPUTDIR=blastout_sce-sce
       OPTIONS=(-outfmt “6 std qlen slen” -evalue 0.001)

    ジョブをサブミットする。

       bias5% qsub -q blast qsub_blast_sce-sce.sh

    結果はblastout_sce-sceディレクトリに格納されるので、それらをまとめてsce-sce.blastとして保存する。

       bias5% cat blastout_sce-sce/* > sce-sce.blast

出力ファイルは、通常の outfmt 6のタブ区切り出力の後の13カラム目以降に、クエリの長さとサブジェクトの長さのカラムが加わっている。

2. Perlスクリプトによる例。scripts/IU/filter_blast.pl をコピーして編集する。スクリプトファイルは coverage_filter.pl とする。

         #!/usr/bin/perl
         $eval_cutoff = 1e-10;
         $file = $ARGV[0];
         open(F, $file) || die "Can't open file\n"; 
         while ($line = <F>) {
             chomp $line;
             @col = split(/\t/, $line); 
             $evalue = $col[10];
             ($q_start, $q_end, $s_start, $s_end) = @col[6,7,8,9];
             ($qlen, $slen) = @col[12, 13];
             if ($evalue <= $eval_cutoff &&
                ($q_end - $q_start + 1) / $qlen > 0.6 &&
                ($s_end - $s_start + 1) / $slen > 0.6) {
                      print $line,"\n";
             }
         }

作成したスクリプトを実行する。

       % ./coverage_filter.pl blastout.sce-sce > blastout.sce-sce.filtered


3. クラスタリングを実行する。

       % slink.pl blastout.sce-sce.filtered > blasotut.sce-sce.hclust
       % add_title.pl sce-sce.hclust sce-spo.tit > sce-sce.hclust_title