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
上記手順では、sce-spo.blastを用いて双方向ベストヒット対を抜き出した。同様の手順をDIAMONDによる検索結果sce-spo.diamond に対して適用し、ex3で用いたdiff_blastout.plを使って結果を比較してみよう。
 