###ChIP-seq解析基礎
####はじめに
本実習の達成目標は、“NGS解析の初心者がNGSデータの一つであるChIP-seqデータに触れ、ChIP-seq解析の流れを概要として掴み、自ら解析するときの足がかりとなる”ことを目指します。本実習で利用する方法は、一般的に利用される方法ではありますが、Biolinux8という限られた環境で行うという性質上、大変遺憾ながら最新の手法や、インストールの如何で個人差の生じるような方法をできるだけ利用しないような配慮がなされています。従って、あくまでも“練習”であり、自分で実際に臨むときは最新の手法やさらに良いソフトウェアを利用することをオススメします。

1. Linux操作については、門田先生、服部先生のLinux基礎の知識を前提にしています。Commandで分からないところがある場合は講義資料を参考にするようにつとめてください。
2. ソフトウェアの実行では、実習生のPC環境によって動作しない事があります。森岡が動作を保証するものではありません。ソフトウェアの動作についてはソフトウェアの開発者に聴くことが重要です。
3. 遅れても焦らずに。まずは講師のデモ・レクチャーを聴いた後に時間を与えますので、その時に周りに聴いたり、先生方に聴いて進むようにしてください。

----

###実習環境の準備
```
#実習フォルダーの作成
mkdir ~/tutorial150806 
#フォルダーへ移動
cd  ~/tutorial150806 

```

##必要なデータのダウンロード

今回の実習に利用するデータをダウンロードしましょう。
google driveに置いてあります。
講義中にDLしておいてください。

[全データ](https://drive.google.com/open?id=0B4oXGzAZTVKeflFlRjlXV3V3dGo5elhTbm9RVUtiVFdodVA0cU1aRVRVYVZES3JkNzZ2bWM)

1. [hg19_chr17](https://drive.google.com/open?id=0B4oXGzAZTVKedWZUZGo3YkJqS0k)



###データ移動させ解凍しておく
ダウンロードできたかどうかは、ブラウザの右上にあるDownloadsをクリックすると確認できます。ダウンロード完了後、以下のコマンドを実行して解凍してください。

```
#ヒトゲノム配列（hg19の染色体17番のデータ）
mv ~/Downloads/hg19_ch17.zip ./
unzip hg19_ch17.zip

mv ~/Downloads/sample.fastq.gz ./
gzip -d sample.fastq.gz

mv ~/Downloads/nazo.fastq.gz ./
gzip -d nazo.fastq.gz

```



----
## 1. ChIP-seq解析の流れ 
ChIP-seqの基本原理を抑えた上で、次の手順で解析実習を行います。

1. ChIP-seq解析の流れ 
2. データの取得とクオリティチェック
3. ゲノムへのマッピング
4. Peak Callに基づくタンパク質-DNA結合領域の検出
5. Peak 領域の意味付けと統合解析

----

## 2. データの取得方法 
論文から、GSEナンバーをcheck。GEOから検索します。
今回は、SoufiらのiPS細胞に関する2012年の論文（Facilitators and Impediments of the Pluripotency Reprogramming Factors' Initial Engagement with the Genome）から**Oct4のChIP-seqデータに興味をもった**と仮定して、データを取得してみよう。
[![Gyazo](http://i.gyazo.com/7c5cbbc731f0cecf4aabbede890d4214.png)](http://gyazo.com/7c5cbbc731f0cecf4aabbede890d4214)
文献の中には、GSEナンバーが書いてあります。
[![Gyazo](http://i.gyazo.com/363b31fd3448c9d967c745a227a69d12.png)](http://gyazo.com/363b31fd3448c9d967c745a227a69d12)
このように、GSEナンバーを元に必要なデータをたどる方が確実に目標に近づくため大変オススメです
（文献をしっかり読んで、再解析のデータがどのようなデータとして得られるかを予想しておくことは重要）。

###GEOでの検索
では、NCBIの遺伝子発現オムニバスGEO, GEOのデータセット検索にアクセスしてみましょう。

[http://www.ncbi.nlm.nih.gov/gds/](http://www.ncbi.nlm.nih.gov/gds/)

検索対象が**GEO Datasets**になっていることを確認して、検索キーワードをiPS Oct4などで検索してみましょう。
[![Gyazo](http://i.gyazo.com/d5cdac9b3a697da97889addec97ab26b.png)](http://gyazo.com/d5cdac9b3a697da97889addec97ab26b)

ところが、目的のSoufiらの論文に１ページ目ではたどり着けません。2012年の論文は現在から既に5年が経過しているために、押し流されているので、やはりもっと限定的なキーワードがよいということです。では次に、GSEナンバーに基づいてみましょう。
[![Gyazo](http://i.gyazo.com/3da37b3105da769e3a42a0e858c9feca.png)](http://gyazo.com/3da37b3105da769e3a42a0e858c9feca)

見事に一撃必殺です。topヒットをクリックしてください。

[![Gyazo](http://i.gyazo.com/43f9f7c5f15d17cb07e2b862343fbdbc.png)](http://gyazo.com/43f9f7c5f15d17cb07e2b862343fbdbc)
GSEはSeriesAccessionなので、その論文の著者がGEOにシリーズとして登録しているデータのデータの概要（アブストラクト）を出してくれています。再解析をするときは、**最低でもこの内容に目を通すことが重要です。**

従って、iPS細胞のOct4に関連するChIP-seqデータが欲しいという漠然とした検索対象でGEOから探すよりも、論文を読んで、研究デザインに基づいて情報を抽出する方が確実な再解析できると思います。もちろん、データ先導的な解析をしたい場合は、前者のような方法も有効ですがその場合はもう少し自動的にデータをフィルタリングする（テキストマイニング）などの工夫を行って、大量のデータを取得する方が望ましいでしょう。

---
###GEOからのダウンロード
ここではGEOの使い方をお話しいたしますが、実際にダウンロードするのは他のテストデータになります。説明だけですが、初心者にはとてもややこしいGSEナンバーからGSMナンバー、SRXナンバーの捌き方を説明しますので、よく聴いておいてください。


[![Gyazo](http://i.gyazo.com/399f7e974b66187a22b4a8f9c4835614.png)](http://gyazo.com/399f7e974b66187a22b4a8f9c4835614)

URL下段には、Download familyや、Supplemental filesとして色々なデータが登録されています。
先にsupplemental filesをみてみると、

- SRP/SRP011/SRP011557		(ftp)	SRA Study
- GSE36570_All_48hrs_MTFBRs.bed.gz	1.9 Mb	(ftp)(http) BED
- GSE36570_DBRs.bed.gz	2.9 Kb	(ftp)(http) BED
- GSE36570_RAW.tar	3.4 Gb	(http)(custom)TAR (of BED, BW)

これらのデータは、生データ(NGSデータ)をグループとしてftpに置いてあるデータや、NGS解析仮定でなんらかの処理が行われたデータ(processed data、ここではBEDファイル)が登録されています。注意するべきは、processed dataは、どんなデータ形式をGEOに置くかは**特に取り決めがあるわけではありません。**解析したデータを公開する目的で著者らが好き勝手におけるものなので、論文によって置かれているデータの形式などが違います。

今回のように１サンプルのダウンロードの場合はDownload familyからが便利です。この項目には、サンプル毎にリンクと**そのサンプルの研究における名前**が書かれてあり、大変便利です。この**GSMナンバーをクリック**し、次のページの下段にある**SRXナンバー**をクリックすればダウンロードできますが、**今回は割愛します。**

クリック以外のダウンロード方法

```
1. wgetを利用する
#SRRナンバーのURLをコピー (wget利用する、NCBI toolkitを使う)
wget -nd ftp://ftp-trace.ncbi.nlm.nih.gov/sra/sra-instant/reads/ByExp/sra/SRX%2FSRX130%2FSRX130060/SRR445816/SRR445816.sra
#ダウンロード後に、sraファイルを解凍する。
fastq-dump　SRR445816.sra 

2. SRRナンバーを引き出してfastq-dump -Aを利用する(NCBI toolkitだけを使う、低速)
fastq-dump -A SRR445816.sra
#sraファイルを探し出し、ダウンロードしつつ解凍もしてくれる。

```


重要なのは、NGSデータなどのリポジトリのデータは、
- GSEナンバー => GSMナンバー => SRX => SRRナンバー (NGSデータの名前)
という流れでアクセスすることで、ある研究 -> 個々のデータのGEO登録ナンバー =>NGSファイルの個々のナンバーまで到達すると得られるということです。

---
##今回のデータの取得とクオリティcheck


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

####fastqcコマンドを使って、クオリティをcheckする。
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

####fastqx_toolkitを使ったQCフィルタリング
QV>=20以上が80%あるreadを残す

```
fastq_quality_filter -q 20 -p 80 -Q33 -i testDataExp.fastq -o testDataExp.q1.fastq
```

先ほどと同様に品質評価を行い、filtering前とfiltering後を比較してみる。

```
fastqc -o q1out141121/ testDataCtrl.q1.fastq
fastqc -o q1out141121/ testDataExp.q1.fastq

```


----
### 3. bowtiteを使ったゲノムへのマッピング

```
bowtie2 –x hg19 –q test1.q1.fastq -N 0 –S test1.sam

```
重要なオプションの解説

```
-x: 参照するゲノムを指定。bowtie2用のインデックス化されたゲノムが必要
-q: 入力配列。fastq形式（.fqか.fastq）
-S: アライメント後の出力ファイル名の指定
-p: 利用するスレッド数
--un: ゲノムにアライメントされなかったfastqファイルを出力するファイル

-5: 5'からトリムする場合の塩基数
-3: 3'からトリムする場合の塩基数
--qc-filter: fastqファイルのPhred Scoreに基づくfiltering (先にqc filteringしていない場合に用いる）
-r: pair-end readのアライメントを行う時に



```


出力結果
```
381587 reads; of these:
  381587 (100.00%) were unpaired; of these:
    3334 (0.87%) aligned 0 times
    368620 (96.60%) aligned exactly 1 time
    9633 (2.52%) aligned >1 times
99.13% overall alignment rate
```

#####samファイルの中身を覗いてみてみよう。

```
head
```


The SAMファイルの情報一覧:

 - Read Name
 - SAM flag
 - chromosome (if read is has no alignment, there will be a "*" here)position (1-based index, "left end of read")
 - MAPQ (マッピングクオリティ, 0=non-unique, >10 probably unique)
 - CIGAR string (insertion (i.e. introns)がリードの中にあるか否かなどに重要。例えば、splicing junctionの決定などにも利用)
 - Name of mate (mate pair information for paired-end sequencing, often "=")
 - Position of mate (mate pair information)
 - Template length (always zero for me)
 - Read Sequence
 - Read Quality
 - Program specific Flags (i.e. HI:i:0, MD:Z:66G6, etc.)


####XSの情報を使って、データをクレンジング
ゲノムに複数アライメントされうるreadは、どこのゲノム領域を読んだ配列か不確かなので、不確かな情報は除外しておく。

```
#クレンジングする前
wc uni.sam
25003

#2カ所以上でmappingされるreadの数
grep “XS” uni.sam > multi.sam 
wc multi.sam
2515

#multi-mappedを除く。
cat grep -v “XS” uni.sam > uq.sam

```


####samからbamファイルへの変換
samファイルのバイナリー形式であるbamファイルへ変換する。


```
samtools view -b -S Exp.sam >Exp.bam
samtools sort -m 1000000000 Exp.bam Exp.sort

samtools view -b -S Ctrl.sam >Ctrl.bam
samtools sort -m 1000000000 Ctrl.bam Ctrl.sort

#中間ファイルを消しておく
rm Exp.sam Exp.bam Ctrl.sam Ctrl.bam

```

#####Picard-toolsを使ったPCR duplicatesの除去

```

java -jar MarkDuplicates.jar INPUT=$fastq_name.sort.bam OUTPUT=$fastq_name.drm.bam METRICS_FILE=$fastq_name.out.metrics AS=true REMOVE_DUPLICATES=true VALIDATION_STRINGENCY=SILENT

```
####bamファイルから、ゲノム上のrepeat領域を除く
ChIP-seqデータはゲノムDNAをシェアリングしているので、ホモポリマーをはじめとしたGCリッチな配列や繰り返し配列が検出されやすい。そこで、reapeatに結合性のタンパク質の場合を除き、reapeat配列にマップされたのリードをあらかじめ除去しておく。

```
intersectBed -abam $fastq_name.drm.bam -b ~/database/hg19_rmsk.bed -v > $fastq_name.drm.rmsk.bed

```

再びbamファイルへ戻す。
```
 "bedToBam -g ~/tools/BEDTools-Version-2.16.2/genomes/mouse.mm9.genome -i $fastq_name.drm.rmsk.bed > $fastq_name.drm.rmsk.bam"
```


----


##4. アライメント後のデータの可視化
###データをUCSC genome browserで見る

```
genomeCoverageBed -ibam Exp.sort.bam -bg -trackline -trackopts 'name=“Exp” color=250,0,0' > exp.bedGraph
genomeCoverageBed -ibam Ctrl.sort.bam -bg -trackline -trackopts 'name=“Ctrl” color=200,50,4' > ctrl.bedGraph
```

1. 保存したexp.bedGraphをUCSCゲノムブラウザーにimportする
2. FileZillaでデスクトップへダウンロードする。
3. http://genome.ucsc.edu/
4. mm10のゲノムトラック
5. http://genome.ucsc.edu/cgi-bin/hgTracks?db=mm10
6. manageCustomTracksを選択
7. add custom tracksでbedGraphファイルを選択
8. submitする
9. 染色体を19番に変更する



----
### 4. Peak Callに基づくタンパク質-DNA結合領域の検出

----
### 5. Peak 領域の意味付けと統合解析