# 実習: BLAST結果のテキスト処理

ex3で行った、出芽酵母と分裂酵母の総当たりBLAST検索で得られた結果sce-spo.blast を用いる。手順の最後で結果をローカルにマシンにコピーしていれば、bias5とローカルはほぼ同じファイル構成になっているはずなので、以下はどちらで行ってもよい。

1)	grepとsed を使ってS.pombeゲノムのFASTAファイルからタイトル行を抜き出したファイルを作成する。ただし、\<tab\>はタブキーを押す。

        % grep ‘^>’ spo.fas | sed ‘s/^>//’ | sed ‘s/ /<tab>/’ > spo.tit

2)	各クエリに対するトップヒットで、かつE-valueが10<sup>-5</sup>以下の場合のみを抽出する。そのためのスクリプトを作成して実行する。以下は、~/scripts/IU/filter_blast.plをテンプレートとして用いて編集して、get_tophit.plというスクリプトとする例。

        % cp ~/scripts/IU/filter_blast.pl get_tophit.pl
        % emacs get_tophit.pl
          （get_tophit.plを編集）
        % ./get_tophit.pl sce-spo.blast > sce-spo.blasttop

3)	タイトル行を抜き出したspo.titを使ってjoinを行い、検索結果にタイトルを付ける。スクリプトadd_title.plは~/scripts/IUの下にある。最初の引数がBLAST結果ファイル、2番目の引数がタイトルファイル、3番目の引数はBLAST結果の何カラム目にタイトル行をつけるエントリー名があるかを指定する。

        % add_title.pl sce-spo.blasttop spo.tit 2 > sce-spo.blasttop.addtit
 
# 補足演習
## 補足演習 1
上記手順では、sce-spo.blastを用いてトップヒットを抜き出した。同様の手順をex3で行ったDIAMONDによる検索結果sce-spo.diamond に対して適用し、diff_blastout.plを使って結果を比較してみよう。

## 補足演習 2
実習で作成したスクリプト get_tophit.pl (or .rb, .py) はトップ1つだけを抜き出すプログラムであった。これを修正して、上位N個のヒットを抜き出すことができるようなプログラム get_tophitN.pl (or .rb, .py)を作成せよ。その際、Nは2番目の引数で指定できるようにすること。

## 補足演習 2 解答

Perlでの例。get_tophit.pl を get_tophitN.pl にコピーしてから編集する。

       #!/usr/bin/perl

       $infile = $ARGV[0];
       $N = $ARGV[1];
       $eval_cutoff = 1e-5;	

       open(F, $infile) || die "Can't open file\n";	

       while ($line = <F>) {
		
           chomp $line;
           @col = split(/\t/, $line);

           $query = $col[0];
           $evalue = $col[10];

           if ($prev_query ne $query) {
              $rank = 1;
           }
           if ($rank <= $N) {
              if ($eval <= $eval_cutoff) {
                 print $line,"\n";
              }
           }
           $prev_query = $query;
           $rank++;
       }
