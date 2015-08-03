###ChIP-seq解析基礎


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
mv ~/Downloads/hg19_chr17.zip ./
unzip hg19_chr17.zip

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
iu@bio[tutorial150806] head sample.fastq           [11:36午後]
@SRR445816.18948743 HWUSI-EAS366_145:3:39:5673:1812/1
ACTCCTGCCTCAGGTGATCCATCCGCCTCAGCCTCT
+
BDGGG@GDGGBG@DDE@ABFGGGB<CFEAE<:???=
@SRR445816.28703832 HWUSI-EAS366_145:3:61:8637:6699/1
ACTGACTCAAATGTTAATCTCCTTTGGCAACACTCT
+
IIIIIIIIIIIIIIIIIIIIIIEIIIIIIIIIIIII
@SRR445816.43211059 HWUSI-EAS366_145:3:94:3572:7097/1
TAAGCCCCTTCTCTTAGGATTTATAACCTCATCACT
```


####Phred scoreに基づくsequencing qualityのチェックをしてみよう

####fastqcコマンドを使って、クオリティをcheckする。
まず出力先のディレクトリを作成し、fastqcを行う(出力ディレクトリーには、日付を入れよう！)。

```
mkdir sample_qcout/
fastqc -o sample_qcout/ sample.fastq

mkdir input_qcount/
fastqc -o input_qcout/ input.fastq

```


出力例

```
iu@bio[tutorial150806] fastqc -o sample_qcout/ sample.fastq
Started analysis of sample.fastq
Approx 5% complete for sample.fastq
Approx 10% complete for sample.fastq
Approx 15% complete for sample.fastq
Approx 20% complete for sample.fastq
Approx 25% complete for sample.fastq
Approx 30% complete for sample.fastq
Approx 35% complete for sample.fastq
Approx 40% complete for sample.fastq
Approx 45% complete for sample.fastq
Approx 50% complete for sample.fastq
Approx 55% complete for sample.fastq
Approx 60% complete for sample.fastq
Approx 65% complete for sample.fastq
Approx 70% complete for sample.fastq
Approx 75% complete for sample.fastq
Approx 80% complete for sample.fastq
Approx 85% complete for sample.fastq
Approx 90% complete for sample.fastq
Approx 95% complete for sample.fastq
Approx 100% complete for sample.fastq
Analysis complete for sample.fastq
iu@bio[tutorial150806]
......
```

結果のhtmlファイルをみてみる。





####fastqx_toolkitを使ったQCフィルタリング
QV>=20以上が80%あるreadを残す

```
fastq_quality_filter -q 20 -p 80 -Q33 -i sample.fastq -o sample.q1.fastq
```

先ほどと同様に品質評価を行い、filtering前とfiltering後を比較してみる。

```
mkdir sample_q1_qcout/
mkdir input_q1_qcout/
fastqc -o sample_q1_qcout/ sample.q1.fastq
fastqc -o input_q1_qcout/ input.q1.fastq

```


----
### 3. bowtie2を使ったゲノムへのマッピング

```
bowtie2 -p4 -N0 -x ./hg19_chr17/hg19_chr17 sample.q1.fastq > sample.sam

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
iu@bio[tutorial150806] bowtie2 -p4 -N0 -x ./hg19_chr17/hg19_chr17 sample.q1.fastq --un sample.un.out > sample.sam
6164507 reads; of these:
  6164507 (100.00%) were unpaired; of these:
    0 (0.00%) aligned 0 times
    1550235 (25.15%) aligned exactly 1 time
    4614272 (74.85%) aligned >1 times
100.00% overall alignment rate
```
#####samファイルの中身を覗いてみてみよう。
先頭から五行表示
```
iu@bio[tutorial150806] head -n5 sample.sam           [12:12午前]
```
```
@HD	VN:1.0	SO:unsorted
@SQ	SN:chr17	LN:81195210
@PG	ID:bowtie2	PN:bowtie2	VN:2.2.4	CL:"/usr/bin/../lib/bowtie2/bin/bowtie2-align-s --wrapper basic-0 -p4 -N0 -x ./hg19_chr17/hg19_chr17 sample.q1.fastq"
SRR445816.15448471	0	chr17	5102645	1	36M	*0	0	CTCCCAGGCTGGAGTGCAGTGGTGCAATCTTGGCTC	HHHHHHHHHHHHHGHHHHFGGGCGGHHHHHHHHHHH	AS:i:0	XS:i:0	XN:i:0	XM:i:0	XO:i:0	XG:i:0	NM:i:0	MD:Z:36	YT:Z:UU
SRR445816.28703832	0	chr17	10949619	1	36M	*	0	0	ACTGACTCAAATGTTAATCTCCTTTGGCAACACTCT	IIIIIIIIIIIIIIIIIIIIIIEIIIIIIIIIIIII	AS:i:-6	XS:i:-6	XN:i:0	XM:i:1	XO:i:0	XG:i:0	NM:i:1	MD:Z:33C2	YT:Z:UU
iu@bio[tutorial150806]  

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
wc sample.sam
25003

#2カ所以上でmappingされるreadの数
grep "XS" sample.sam > sample.multi.sam 
wc sample.multi.sam
2515

#multi-mappedを除く。
grep -v "XS" sample.sam > sample.uq.sam

```


####samからbamファイルへの変換
samファイルのバイナリー形式であるbamファイルへ変換する。

```
samtools view -bS sample.uq.sam >sample.uq.bam
samtools sort sample.uq.bam sample.uq.sort

samtools view -b -S input.uq.sam >inuput.uq.bam
samtools sort input.uq.bam input.uq.sort

#ls -alをつかって、ファイルサイズを確認しておく。
ls -al

#中間ファイルを消しておく
rm sample.sam input.bam sample.uq.sam input.uq.bam

```

#####Picard-toolsを使ったPCR duplicatesの除去

```

picard-tools MarkDuplicates INPUT=sample.uq.sort.bam OUTPUT=sample.uq.sort.drm.bam METRICS_FILE=sample.uq.sort.metrics AS=true REMOVE_DUPLICATES=true VALIDATION_STRINGENCY=SILENT

```

出力結果
```
iu@bio[tutorial150806] picard-tools MarkDuplicates INPUT=sample.uq.sort.bam OUTPUT=sample.uq.sort.drm.bam METRICS_FILE=sample.uq.sort.metrics AS=true REMOVE_DUPLICATES=true VALIDATION_STRINGENCY=SILENT

[Mon Aug 03 01:30:21 JST 2015] net.sf.picard.sam.MarkDuplicates INPUT=[sample.uq.sort.bam] OUTPUT=sample.uq.sort.drm.bam METRICS_FILE=sample.uq.sort.metrics REMOVE_DUPLICATES=true ASSUME_SORTED=true VALIDATION_STRINGENCY=SILENT    PROGRAM_RECORD_ID=MarkDuplicates PROGRAM_GROUP_NAME=MarkDuplicates MAX_SEQUENCES_FOR_DISK_READ_ENDS_MAP=50000 MAX_FILE_HANDLES_FOR_READ_ENDS_MAP=8000 SORTING_COLLECTION_SIZE_RATIO=0.25 READ_NAME_REGEX=[a-zA-Z0-9]+:[0-9]:([0-9]+):([0-9]+):([0-9]+).* OPTICAL_DUPLICATE_PIXEL_DISTANCE=100 VERBOSITY=INFO QUIET=false COMPRESSION_LEVEL=5 MAX_RECORDS_IN_RAM=500000 CREATE_INDEX=false CREATE_MD5_FILE=false
[Mon Aug 03 01:30:21 JST 2015] Executing as iu@bio on Linux 3.13.0-57-generic amd64; OpenJDK 64-Bit Server VM 1.7.0_79-b14; Picard version: 1.105() JdkDeflater
INFO	2015-08-03 01:30:22	MarkDuplicates	Start of doWork freeMemory: 30647024; totalMemory: 31457280; maxMemory: 620756992
INFO	2015-08-03 01:30:22	MarkDuplicates	Reading input file and constructing read end information.
INFO	2015-08-03 01:30:22	MarkDuplicates	Will retain up to 2463321 data points before spilling to disk.
WARNING	2015-08-03 01:30:22	AbstractDuplicateFindingAlgorithm	Default READ_NAME_REGEX '[a-zA-Z0-9]+:[0-9]:([0-9]+):([0-9]+):([0-9]+).*' did not match read name 'SRR445816.33226380'.  You may need to specify a READ_NAME_REGEX in order to correctly identify optical duplicates.  Note that this message will not be emitted again even if other read names do not match the regex.
INFO	2015-08-03 01:30:25	MarkDuplicates	Read     1,000,000 records.  Elapsed time: 00:00:02s.  Time for last 1,000,000:    2s.  Last read position: chr17:53,093,914
INFO	2015-08-03 01:30:25	MarkDuplicates	Tracking 0 as yet unmatched pairs. 0 records in RAM.
INFO	2015-08-03 01:30:26	MarkDuplicates	Read 1550235 records. 0 pairs never matched.
INFO	2015-08-03 01:30:27	MarkDuplicates	After buildSortedReadEndLists freeMemory: 242052288; totalMemory: 365953024; maxMemory: 620756992
INFO	2015-08-03 01:30:27	MarkDuplicates	Will retain up to 19398656 duplicate indices before spilling to disk.
INFO	2015-08-03 01:30:27	MarkDuplicates	Traversing read pair information and detecting duplicates.
INFO	2015-08-03 01:30:27	MarkDuplicates	Traversing fragment information and detecting duplicates.
INFO	2015-08-03 01:30:27	MarkDuplicates	Sorting list of duplicate records.
INFO	2015-08-03 01:30:27	MarkDuplicates	After generateDuplicateIndexes freeMemory: 347730928; totalMemory: 506462208; maxMemory: 620756992
INFO	2015-08-03 01:30:27	MarkDuplicates	Marking 159965 records as duplicates.
INFO	2015-08-03 01:30:27	MarkDuplicates	Found 0 optical duplicate clusters.
INFO	2015-08-03 01:30:39	MarkDuplicates	Before output close freeMemory: 517976680; totalMemory: 523239424; maxMemory: 620756992
INFO	2015-08-03 01:30:46	MarkDuplicates	After output close freeMemory: 507489848; totalMemory: 512753664; maxMemory: 620756992
[Mon Aug 03 01:30:46 JST 2015] net.sf.picard.sam.MarkDuplicates done. Elapsed time: 0.41 minutes.
Runtime.totalMemory()=512753664

```

####bamファイルから、ゲノム上のrepeat領域を除く
ChIP-seqデータはゲノムDNAをシェアリングしているので、ホモポリマーをはじめとしたGCリッチな配列や繰り返し配列が検出されやすい。そこで、reapeatに結合性のタンパク質の場合を除き、reapeat配列にマップされたのリードをあらかじめ除去しておく。

- [UCSCからリピート配列のBED配列の取得](https://github.com/suimye/NGS_handson2015/wiki/repeat-region-from-UCSC_table_browser)。

```
intersectBed -abam sample.uq.sort.drm.bam -b hg19.rmsk.2.bed -v > sample.uq.drm.rmsk.bam

```

再びbamファイルへ戻す。

```
wget "https://github.com/arq5x/bedtools/blob/master/genomes/human.hg19.genome"
```

```
 "bedToBam -g hg19.genome -i sample.drm.rmsk.bed > sample.drm.rmsk.bam"
```


----


##4. アライメント後のデータの可視化
###データをUCSC genome browserで見る

```
genomeCoverageBed -ibam sample.uq.drm.rmsk.bam -bg -trackline -trackopts 'name="sample" color=250,0,0' > sample.bedGraph
genomeCoverageBed -ibam input.uq.drm.rmsk.bam -bg -trackline -trackopts 'name="input" color=250,0,0' > input.bedGraph
```

1. [UCSC genome browserへアクセス](https://genome.ucsc.edu/cgi-bin/hgGateway?hgsid=437767555_PYu2OZmUAhG5jdCG3P1ffOmUgmuA)
2. hg19のゲノムトラックであることを確認
3. manageCustomTracksを選択
4. add custom tracksでbedGraphファイルを選択
5. 作成したbedGraphをsubmitする

####Upload中の画面
[![Gyazo](http://i.gyazo.com/4d6e20f7a810dc4addbd836792e571f1.png)](http://gyazo.com/4d6e20f7a810dc4addbd836792e571f1)

6. uploadが完了すれば次のような画面になるので、go genome browserをクリック
[![Gyazo](http://i.gyazo.com/398c65eb9e0a049d99e5273f548a0c93.png)](http://gyazo.com/398c65eb9e0a049d99e5273f548a0c93)

**なおこの画面では、自分が入れたファイル（custom track）を管理することができる**
- カスタムトラックの追加
- カスタムトラックの削除
- 名前をクリックすれば名前を変更可能

7. zoom out x100

[![Gyazo](http://i.gyazo.com/e610094a7ead2b870e9484b3eab7e282.png)](http://gyazo.com/e610094a7ead2b870e9484b3eab7e282)

8. カスタムトラックのところで、右クリック。**dense**から**full**に変更する
 - ブラウザの下にあるCustom Tracksのところからも操作可能

9. TP53を入力し、GOを押す。

[![Gyazo](http://i.gyazo.com/9b7b6ac7489171c472af3ed3631a19f8.png)](http://gyazo.com/9b7b6ac7489171c472af3ed3631a19f8)





```

```

----
### 4. Peak Callに基づくタンパク質-DNA結合領域の検出

```
macs14 -t sample.uq.drm.rmsk.bam  --name=Oct4 -c input.uq.drm.rmsk.bam -f BAM -g hs -- wig
#ノイズフィルタリング前のデータでもやってみよう！
macs14 -t sample.sort.bam  --name=Oct4 -c input.sort.bam -f BAM -g hs -- wig

```
```
iu@bio[tutorial150806] macs14 -t sample.uq.bam  --name=Oct4 -c input.uq.bam -f BAM -g hs -- wig 
INFO  @ Tue, 04 Aug 2015 00:49:18: 
# ARGUMENTS LIST:
# name = Oct4
# format = BAM
# ChIP-seq file = sample.uq.bam
# control file = input.uq.bam
# effective genome size = 2.70e+09
# band width = 300
# model fold = 10,30
# pvalue cutoff = 1.00e-05
# Large dataset will be scaled towards smaller dataset.
# Range for calculating regional lambda is: 1000 bps and 10000 bps
 
INFO  @ Tue, 04 Aug 2015 00:49:18: #1 read tag files... 
INFO  @ Tue, 04 Aug 2015 00:49:18: #1 read treatment tags... 
INFO  @ Tue, 04 Aug 2015 00:49:18: tag size: 36 
INFO  @ Tue, 04 Aug 2015 00:49:23:  1000000 
INFO  @ Tue, 04 Aug 2015 00:49:27: #1.2 read input tags... 
INFO  @ Tue, 04 Aug 2015 00:49:31: #1 tag size is determined as 36 bps 
INFO  @ Tue, 04 Aug 2015 00:49:31: #1 tag size = 36 
INFO  @ Tue, 04 Aug 2015 00:49:31: #1  total tags in treatment: 1550235 
INFO  @ Tue, 04 Aug 2015 00:49:31: #1 user defined the maximum tags... 
INFO  @ Tue, 04 Aug 2015 00:49:31: #1 filter out redundant tags at the same location and the same strand by allowing at most 1 tag(s) 
INFO  @ Tue, 04 Aug 2015 00:49:31: #1  tags after filtering in treatment: 1390243 
INFO  @ Tue, 04 Aug 2015 00:49:31: #1  Redundant rate of treatment: 0.10 
INFO  @ Tue, 04 Aug 2015 00:49:31: #1  total tags in control: 826805 
INFO  @ Tue, 04 Aug 2015 00:49:31: #1 user defined the maximum tags... 
INFO  @ Tue, 04 Aug 2015 00:49:31: #1 filter out redundant tags at the same location and the same strand by allowing at most 1 tag(s) 
INFO  @ Tue, 04 Aug 2015 00:49:32: #1  tags after filtering in control: 754511 
INFO  @ Tue, 04 Aug 2015 00:49:32: #1  Redundant rate of control: 0.09 
INFO  @ Tue, 04 Aug 2015 00:49:32: #1 finished! 
INFO  @ Tue, 04 Aug 2015 00:49:32: #2 Build Peak Model... 
INFO  @ Tue, 04 Aug 2015 00:49:36: #2 number of paired peaks: 10458 
INFO  @ Tue, 04 Aug 2015 00:49:36: #2 finished! 
INFO  @ Tue, 04 Aug 2015 00:49:36: #2 predicted fragment length is 49 bps 
INFO  @ Tue, 04 Aug 2015 00:49:36: #2.2 Generate R script for model : Oct4_model.r 
INFO  @ Tue, 04 Aug 2015 00:49:36: #3 Call peaks... 
INFO  @ Tue, 04 Aug 2015 00:49:36: #3 shift treatment data 
INFO  @ Tue, 04 Aug 2015 00:49:36: #3 merge +/- strand of treatment data 
INFO  @ Tue, 04 Aug 2015 00:49:37: #3 call peak candidates 
INFO  @ Tue, 04 Aug 2015 00:49:42: #3 shift control data 
INFO  @ Tue, 04 Aug 2015 00:49:42: #3 merge +/- strand of control data 
INFO  @ Tue, 04 Aug 2015 00:49:42: #3 call negative peak candidates 
INFO  @ Tue, 04 Aug 2015 00:49:46: #3 use control data to filter peak candidates... 
INFO  @ Tue, 04 Aug 2015 00:49:56: #3 Finally, 5679 peaks are called! 
INFO  @ Tue, 04 Aug 2015 00:49:56: #3 find negative peaks by swapping treat and control 
INFO  @ Tue, 04 Aug 2015 00:50:08: #3 Finally, 1638 peaks are called! 
INFO  @ Tue, 04 Aug 2015 00:50:08: #4 Write output xls file... Oct4_peaks.xls 
INFO  @ Tue, 04 Aug 2015 00:50:08: #4 Write peak bed file... Oct4_peaks.bed 
INFO  @ Tue, 04 Aug 2015 00:50:08: #4 Write summits bed file... Oct4_summits.bed 
INFO  @ Tue, 04 Aug 2015 00:50:08: #4 Write output xls file for negative peaks... Oct4_negative_peaks.xls 
INFO  @ Tue, 04 Aug 2015 00:50:08: #5 Done! Check the output files! 

```

----
### 5. Peak 領域の意味付けと統合解析