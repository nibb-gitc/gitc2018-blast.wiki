# 実習: 双方向ベストヒットによるオーソログ解析

ex3, ex4で用いた ~/work_IU/sce-spo.blast を用いる。

1) bit-score の順にソートする。

       % sort –k 12,12nr sce-spo.blast > sce-spo.blast.sorted

2) 双方向ベストヒットをとる

       % bbh.pl sce-spo.blast.sorted > sce-spo.bbh

双方向ベストヒットをとる（条件を緩めたバージョン）

       % bbh2.pl sce-spo.blast.sorted >sce-spo.bbh2

3) sce-spo.bbh2の結果をクラスタリングする

       % slink.pl sce-spo.bbh2 > sce-spo.oclust

4)	タイトルをつける。

        % grep –h ‘^>’ sce.fas spo.fas | sed ‘s/^>//’ | sed ‘s/ /<tab>/’ > sce-spo.tit
        % add_title.pl sce-spo.oclust sce-spo.tit > sce-spo.oclust_title
 
