ホームディレクトリに以下のディレクトリがある。
* scripts/IU: スクリプトファイル
* data/IU: データファイル
    * sce.fas: 出芽酵母ゲノム中のタンパク質配列
    * spo.fas: 分裂酵母ゲノム中のタンパク質配列

実習環境を構築する。実習用ディレクトリをwork_IUとし、そこにdata/IU上の配列ファイルをコピーする。

       % mkdir work_IU
       % cd work_IU
       % cp ~/data/IU/*.fas .

# 実習：総当たり検索の実行
## クエリ配列集合を分割して並列にBLAST実行する

1) 本実習は生物情報解析システム(bias5)上で行うので、まずにbias5ログインする。

       % ssh bias5.nibb.ac.jp

bias5上もMacと同様のディレクトリ構成になっている。以下、コマンド行頭の `bias5%` はbias5上のプロンプト、単なる`%`はMac上のプロンプトを表す。

2) bias5上でも同様の実習環境を構築する。

       bias5% mkdir work_IU
       bias5% cd work_IU
       bias5% cp ~/data/IU/*.fas .

4) BLASTインデックスを作成する。データベース名はspoとする。

       bias5% makeblastdb -in spo.fas -out spo -dbtype prot -parse_seqids

5) スクリプトsplit_seq.plを使って配列を分割する。スクリプトの中身は~/scripts/IU/split_seq.plを参照。

       bias5% split_seq.pl sce.fas

6) qsub_blast.sh というスクリプトが生成されるので、これをemacsやviなどで編集する。検索対象DB名をnrからspoにする。

       bias5% emacs qsub_blast.sh

7) ジョブをサブミットする。キューとして、今回の実習向けに特別に設定されたblastキューを指定する(-q blast)。

       bias5% qsub –q blast qsub.blast.sh

8) 終了したら結果をまとめる

       bias5% cat blastout_sce/sce.blast.* > sce-spo.blast

9) ファイルを手元のマシン上に作業ディレクトリ上にコピーする。

       bias5% exit
       % cd ~/work_IU
       % scp bias5:data/IU/sce-spo.blast .

## DIAMONDによる総当たり検索
前項で行ったのと全く同じ検索をDIAMONDで行う。DIAMONDによる検索は軽いので、以下は、bias5にログインして行っても、mac上で行ってもよい。

1) DIAMOND用のインデックスの作成

       % diamond makedb –-in spo.fas –-db spo

2) DIAMONDによる検索の実行

       % diamond blastp --query sce.fas --db spo --out sce-spo.diamond --threads 4 –sensitive

3) 結果の行数をsce-spo.blastと比べてみよ。より詳細な比較を行うため、~/scripts/IUフォルダに、ヒットした配列対の内容を比較するスクリプトdiff_blastout.plが用意されている。以下を実行してみよ。

       % diff_blastout.pl sce-spo.blast sce-spo.diamond

結果にはかなりの違いがあることが分かる。ただし、上位のヒットだけを見るとそれほどの違いはない。これは、以下の実習で行うベストヒットや双方向ベストヒットをとった上で、上記の比較を行ってみると分かる。