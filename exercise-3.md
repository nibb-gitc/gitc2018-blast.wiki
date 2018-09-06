# 準備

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
## クエリ配列集合を分割して並列にBLASTを実行する

1) 本実習は生物情報解析システム(bias5)上で行うので、まずにbias5ログインする。

       % ssh ユーザ名@bias5.nibb.ac.jp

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
       % scp ユーザ名@bias5:work_IU/sce-spo.blast .

## DIAMONDによる総当たり検索
前項で行ったのと全く同じ検索をDIAMONDで行う。DIAMONDによる検索は軽いので、以下は、bias5にログインして行っても、mac上で行ってもよい。

1) DIAMOND用のインデックスの作成

       % diamond makedb –-in spo.fas –-db spo

2) DIAMONDによる検索の実行

       % diamond blastp --query sce.fas --db spo --out sce-spo.diamond --threads 4 –sensitive

3) 結果の行数をsce-spo.blastと比べてみよ。より詳細な比較を行うため、~/scripts/IUフォルダに、ヒットした配列対の内容を比較するスクリプトdiff_blastout.plが用意されている。以下を実行してみよ。

       % diff_blastout.pl sce-spo.blast sce-spo.diamond

結果にはかなりの違いがあることが分かる。ただし、上位のヒットだけを見るとそれほどの違いはない。これは、以下の実習で行うベストヒットや双方向ベストヒットをとった上で、上記の比較を行ってみると分かる。

# 補足演習
1) 上記の実習では、sce.fasをクエリ、spo.fasをデータベースとして検索を行った。逆にspo.fasをクエリ、sce.fasをデータベースとして、同様の手順でblastpを実行して結果をspo-sce.blast というファイルに格納せよ（オプションも同様に出力フォーマット6、E-valueのカットオフ0.001とする）。結果の行数を実習１と比較せよ。

2) 1で見たように、クエリとデータベースを交換すると、ある程度結果に違いが出る。これは、BLASTが近似的な検索を行っているためと思われる。そこで、より正確な結果を得るには2つの検索結果をマージして、同じ配列の組合せについてはスコアの大きい方の結果をとるという方法が考えられる。sce-spo.blast とspo-sce.blastについてこの処理を行え。

（ヒント）一方の結果のクエリとサブジェクトを入れ替えて揃えた上で、2つのファイルを連結する。ただし、クエリとサブジェクトの入れ換えは、エントリ名だけでなく、アライメントの開始位置と終了位置についても必要。連結したファイル中で、1カラム目と2カラム目が同じ行については，スコアが最も大きい行のみを出力する。

## 補足演習　解答
1) sceに対するBLASTインデックスの作成

       % makeblastdb -in sce.fas -out sce -dbtype prot -parse_seqids

   ローカルの計算機で直接実行する場合は以下を実行（4スレッド使用）

       % blastp –db sce –query spo.fas –outfmt 6 –evalue 0.001 –num_threads 4 > spo-sce.blast

   クラスタ計算機で実行する場合は以下の1-4の手順を実行
   1) split_seq.plを使ってspo.fasファイルを分割する

          % ./split_seq.pl spo.fas

   2) qsub_blast.sh を編集して、検索対象DB名をsceにする。

   3) ジョブをサブミットする

          % qsub –q blast qsub.blast.sh

   4) 終了したら結果をまとめる

          % cat blastout_spo/spo.blast.* > spo-sce.blast

  結果ファイルの行数をカウント

       % wc sce-spo.blast spo-sce.blast

2) 以下はawkとsortを使った処理を紹介するが、手順がやや煩雑なので、インタラクティブに実行するよりは、スクリプトとして組んだ方がよいだろう。

まずクエリとサブジェクトを入れ替えるため、1カラム目と2カラム目（エントリー名）、および7,8カラム目と9,10カラム目（アライメントの開始位置と終了位置）を入れ替える。BEGINブロックは、出力のセパレータをタブにするために必要。

       % awk ‘BEGIN{OFS=”\t”}{print $2,$1,$3,$4,$5,$6,$9,$10,$7,$8,$11,$12}’ spo-sce.blast > spo-sce.blast.rev

２つのファイルを連結

       % cat sce-spo.blast spo-sce.blast.rev > sce-spo.blast.concat

ファイルをスコアの大きい順にソートした後、1カラム目と2カラム目（＝2つのエントリー名）(-k 1,2)で安定的に(-s)ソートした上で、最初の行（＝スコアが最大の行）のみを出力する(-u)。なお、安定的なソートとは、キーの値（今の場合2つのエントリー名の対）が同じときは元の順番（スコアの大きい順）を保持するようなソートである。

       % sort –k 12,12nr sce-spo.blast.concat | sort –k 1,2 –s –u > sce-spo.blast2

