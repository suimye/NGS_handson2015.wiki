###ChIP-seq解析基礎
####はじめに
本実習の達成目標は、“NGS解析の初心者がNGSデータの一つであるChIP-seqデータに触れ、ChIP-seq解析の流れを概要として掴み、自ら解析するときの足がかりとなる”ことを目指します。本実習で利用する方法は、一般的に利用される方法ではありますが、Biolinux8という限られた環境で行うという性質上、大変遺憾ながら最新の手法や、インストールの如何で個人差の生じるような方法をできるだけ利用しないような配慮がなされています。従って、あくまでも“練習”であり、自分で実際に臨むときは最新の手法やさらに良いソフトウェアを利用することをオススメします。

1. Linux操作については、門田先生、服部先生のLinux基礎の知識を前提にしています。Commandで分からないところがある場合は講義資料を参考にするようにつとめてください。
2. ソフトウェアの実行では、実習生のPC環境によって動作しない事があります。森岡が動作を保証するものではありません。ソフトウェアの動作についてはソフトウェアの開発者に聴くことが重要です。
3. 遅れても焦らずに。まずは講師のデモ・レクチャーを聴いた後に時間を与えますので、その時に周りに聴いたり、先生方に聴いて進むようにしてください。

----
### 1. ChIP-seq解析の流れ 
ChIP-seqの基本原理を抑えた上で、次の手順で解析実習を行います。実習の詳しい解説は講義をご参照ください。

1. ChIP-seq解析の流れ 
2. データの取得とクオリティチェック
3. ゲノムへのマッピング
4. Peak Callに基づくタンパク質-DNA結合領域の検出
5. Peak 領域の意味付けと統合解析

----
### 2. データの取得とクオリティチェック 
論文から、GSEナンバーをcheck。GEOへアクセスして検索する。
今回は、iPS細胞の2012年の論文（Facilitators and Impediments of the Pluripotency Reprogramming Factors' Initial Engagement with the Genome）からOct4のChIP-seqデータに興味をもったと仮定して、データを取得してみよう。
論文は、次のようなものである。
[![Gyazo](http://i.gyazo.com/7c5cbbc731f0cecf4aabbede890d4214.png)](http://gyazo.com/7c5cbbc731f0cecf4aabbede890d4214)

まずはNCBIの遺伝子発現オムニバスGEO, GEOのデータセット検索にアクセスしてみる。
[http://www.ncbi.nlm.nih.gov/gds/](http://www.ncbi.nlm.nih.gov/gds/)
検索対象をGEO Datasetsになっていることを確認して、検索キーワードをiPS Oct4などで検索してみる。
[Gyazo](https://gyazo.com/d5cdac9b3a697da97889addec97ab26b)
ところが、目的のSoufiらの論文に１ページ目ではたどり着けないことがわかる。2012年の論文は現在から既に5年が経過しているために、押し流されているので、やはりもっと限定的なキーワードがよい。

論文はiPS細胞の論文、そしてOct4のChIP-seqデータを取得したいとする。
例えば、次のようにiPS, Oct4をキーワードとして検索してみると、

fastqファイルを取得したら、shell環境で念のために中身のデータを確認してみる。

head commandの復習: 中身をheadコマンドで確認してみると

```
[morioka@saty ~]$ head testDataCtrl.fastq
@MARPLE:1:100:1000:247#0/1
CCCATTTCCATCTTAACTTTCTTTTTCAATGCCAGT
+
BBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBB
@MARPLE:1:100:1001:335#0/1
GGTTGAAGGAGAAAGACAGACTGGCAGAGAGGCACA
+
c^Wc`^BBBBBBBBBBBBBBBBBBBBBBBBBBBBBB
@MARPLE:1:100:1001:715#0/1
```
1つのsequenced readにつき

####Phred scoreに基づくsequencing qualityのチェックをしてみよう
重要なことはディレクトリを作ること

####biolinux8に付いているfastqcコマンドを使って、クオリティをcheckする。
まず出力先のディレクトリを作成し、fastqcを行う(出力ディレクトリーには、日付を入れよう！)。

```
mkdir out141121/
fastqc -o out141121/ testDataCtrl.fastq
fastqc -o out141121/ testDataExp.fastq
```


出力例
```
[morioka@saty ~]$ fastqc -o out141121/ testDataExp.fastq
Started analysis of testDataEx.fastq
Approx 5% complete for testDataEx.fastq
Approx 10% complete for testDataEx.fastq
Approx 15% complete for testDataEx.fastq
Approx 20% complete for testDataEx.fastq
Approx 25% complete for testDataEx.fastq
Approx 30% complete for testDataEx.fastq
Approx 35% complete for testDataEx.fastq
Approx 40% complete for testDataEx.fastq
Approx 45% complete for testDataEx.fastq
Approx 50% complete for testDataEx.fastq
Approx 55% complete for testDataEx.fastq
Approx 60% complete for testDataEx.fastq
......
```

結果のhtmlファイルをダウンロードして中身をみてみる。

----
### 3. ゲノムへのマッピング

----
### 4. Peak Callに基づくタンパク質-DNA結合領域の検出

----
### 5. Peak 領域の意味付けと統合解析