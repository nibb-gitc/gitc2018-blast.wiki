# 実習: 双方向ベストヒットによるオーソログ解析

ex3, ex4で用いた ~/work_IU/sce-spo.blast を用いる。

1) bit-score の大きい順にソートする。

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

## 補足演習
1) 上記手順では、sce-spo.blastを用いて双方向ベストヒット対を抜き出した。同様の手順をDIAMONDによる検索結果sce-spo.diamond に対して適用し、ex3で用いたdiff_blastout.plを使って結果を比較してみよう。

1) ここでで行った総当たりのホモロジー検索やクラスタリングの手順は、クエリとデータベースに同じ配列セットを指定することにより、ゲノム内のホモログであるパラログの解析を行うのにも使える。クエリとデータベースにsceを指定して、出芽酵母ゲノムにおけるパラログのクラスタリングを行ってみよう。ただし、この場合単連結クラスタリングでクラスタリングすると、相同性があるとは言えない配列がつながった巨大なクラスターができる危険性がより大きくなる。そこで、E-valueの閾値を10<sup>-10</sup>とより厳しくし、クエリ、サブジェクトともに、アライメントカバレッジが60%以上という条件をつけて結果をフィルタリングしてからクラスタリングすることにする。

    1)	ex3と同様の手順でsce.fasをクエリとデータベースに指定したblastp検索を行え。ただし、カバレッジを計算するために、-outfmt 6のオプション指定において、通常の出力(std)に加えて、クエリの長さ(qlen)およびサブジェクトの長さ(slen)を合わせて出力せよ。また、実行時のE-valueの閾値は実習1と同じ0.001とせよ。
    2)	出力結果から、e-valueが10<sup>-10</sup>以下で、クエリカバレッジ (q_end – q_start + 1) / qlenおよびサブジェクトカバレッジ(s_end – s_start + 1) / slen が0.6以上という条件を満たす結果のみを抽出せよ。ex4でも用いたfilter_blastスクリプトをテンプレートとしたスクリプトとして作成せよ。
    3)	抽出した結果に対して、本実習の3), 4)の手順を行い、クラスタリングを実行せよ。


３) ゲノムのデータはNCBIのウェブページ(http://www.ncbi.nlm.nih.gov) からダウンロードできる。トップページからプルダウンメニューでデータベースに”Genome”を指定して、キーワードに生物種名を指定してゲノムデータを検索し、表示されたページの上方の枠内にあるDownload sequences in FASTA format の(genome/transcript/protein)のリンクをクリックすることによってそれぞれの配列がダウンロードできる。興味のある生物2種のタンパク質配列をダウンロードして、実習1,2の手順によってオーソログ解析を行ってみよう。その際、テキストの実習でも行ったように、配布されたファイルのエントリ名に適当な生物種名のコードを付加した上で解析するとよい。以下は、<i>S. cerevisiae</i>のタンパク質配列の各エントリー名にsce:という生物種コードを付加し、sce.fasという名前で保存する例である。

       % sed 's/^>/>sce:/' GCF_000146045.2_R64_protein.faa > sce.fas

## 補足演習　解答

 