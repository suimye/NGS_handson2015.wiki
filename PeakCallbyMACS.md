----
### 4. Peak Callに基づくタンパク質-DNA結合領域の検出

今回は、Biolinux8で利用できるMACS14を利用します。
ノイズフィルタリングを行った前と後のデータでpeak callの結果を比較しましょう!!!


```
#ノイズフィルタリング後のデータ
macs14 -t sample.uq.drm.rmsk.bam  --name=Oct4 -c input.uq.drm.rmsk.bam -f BAM -g hs -- wig
#ノイズフィルタリング前のデータでもやってみよう！
macs14 -t sample.bam  --name=Oct4_before -c input.bam -f BAM -g hs -- wig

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



**MACSの解析結果**
[MACSの出力の説明について](https://cell-innovation.nig.ac.jp/wiki/tiki-index.php?page=MACS)

1. peaks.xls
	- chr	染色体番号		
	- start	ピークの開始	
	- end	ピークの終了位置		
	- length	ピーク領域の長さ
	- summit	ピークの頂点の開始位置からの相対位置
	- tags	ピーク領域のタグ数
	- -10*LOG10(pvalue)
	- fold_enrichment	基準からの倍差
	- FDR(％)	％表示したFDR値

2. negative_peaks.xls
	- ctrl側のピークの情報 
3. peaks.bed

**Peak.bedの概要**
1. 染色体番号
2. 開始座標
3. 終了座標	
4. Peak ID
5. スコア
Peak.bedファイルはIGVでのpeak位置確認や、その他の解析のために整形・利用できる。

**Rを使ってtag-shift peakのモデルの具合をcheckする**

```
R --vanilla < Oct4_before_model.r
```


[![Gyazo](http://i.gyazo.com/ab8c847487de702db9e89ef8bf04e8e2.png)](http://gyazo.com/ab8c847487de702db9e89ef8bf04e8e2)


###良いPeakを拾って、詳細な解析のための下準備をする
**今回はscoreの高い順番に50 peakを取得**


```
cat Oct4_peaks.bed |sort -k5 -n -r  >Oct4_peaks.sort.bed 
```

headで確認して見ると
```
head Oct4_peaks.sort.bed 
chr17	25301798	25304698	MACS_peak_662	3100.00
chr17	25287092	25288357	MACS_peak_648	2425.18
chr17	25268055	25269504	MACS_peak_632	2202.03
chr17	25285964	25286720	MACS_peak_647	1622.51
chr17	81181350	81182196	MACS_peak_2505	1606.45
chr17	51183091	51183752	MACS_peak_1618	1515.69
chr17	25288564	25289503	MACS_peak_649	1464.25
chr17	22021833	22022232	MACS_peak_594	1229.63
chr17	22023645	22023897	MACS_peak_599	1055.50
chr17	22022568	22022976	MACS_peak_596	986.64
```
top50を取得

```
head -n50 Oct4_peaks.sort.bed >top50.bed

```

#タンパク質結合領域のDNA配列情報の取得


##1. IGVを使う



##champion peakのTFBS searchをやってみよう
- どうやら、MACS_peak_662がNo.1らしい。
- IGVでMACS_peak_662をsearch.
- peakの領域の塩基配列を取得する
- [physbinder](http://bioit.dmbr.ugent.be/physbinder/index.php)にて、TFBS search



###マルチファスタをつくり、motif discovery analysisをしてみよう

```
#summitは、領域が小さいので、前後20bpほど追加する。
cat top50.bed |perl -e 'while(<>){my($chr,$st,$en,$id,$score)=split/\t/; $st=$st -10; $en=$en +10; print "$chr\t$st\t$en\t$id\t$score";}' >top50.plus.bed

#top50のdataからdata rangeを使って、blastdbcmdのコマンドを作成する。

cat top50.plus.bed|cut -f1,2,3,4|sed 's/\t/-/g'|sed 's/chr17-/blastdbcmd -db hg19_chr17.fa -entry all -range /' |sed 's/-MACS_/ >/'>top50fasta.sh

```

```
iu@bio[tutorial150806] cat peak_1044               [ 1:24午前]
>gnl|BL_ORD_ID|0:33981997-33982008 chr17
TAAGATTTGCCG

u@bio[tutorial150806] cat peak_* >top50.mfa       [ 1:28午前]
iu@bio[tutorial150806] head top50.mfa              [ 1:29午前]
>gnl|BL_ORD_ID|0:33981997-33982008 chr17
TAAGATTTGCCG
>gnl|BL_ORD_ID|0:41231735-41231746 chr17
GTGAGAACCAAT
>gnl|BL_ORD_ID|0:51183370-51183381 chr17
TCCCCTATTCTC
>gnl|BL_ORD_ID|0:57248285-57248296 chr17
AACACACAGCTC
>gnl|BL_ORD_ID|0:57249598-57249609 chr17
GTTCCGCCCCAG
iu@bio[tutorial150806] rm peak_*                   [ 1:29午前]
rm: remove regular file ‘peak_1044’? ^C
iu@bio[tutorial150806] rm -f peak_*                [ 1:29午前]

```

##Motif Discovery Analysis
[MEME-ChIP](http://meme.ebi.edu.au/meme/doc/meme-chip.html)へアクセスする

[![Gyazo](http://i.gyazo.com/7188aeee17e5b3ee5872fa2f3a213828.png)](http://gyazo.com/7188aeee17e5b3ee5872fa2f3a213828)

- 左のタブのMotif Discoveryをクリック
- MEME-ChIPを選択 

[![Gyazo](http://i.gyazo.com/ea3b64dd933ecbcbb8c59e99eb90e0ea.png)](http://gyazo.com/ea3b64dd933ecbcbb8c59e99eb90e0ea)

**重要なパラメータについて**
- How many motifs should MEME find?
   - 与えた配列に対して、全体でいくつのmotifを見つけさせるか
- What width motifs should MEME find?
   - motifの大きさ
- How many sites per motif is acceptable?
   - 発見したmotifが利用している配列の数

####結果の画面
[![Gyazo](http://i.gyazo.com/b399a70e72a733ff902b4c57887c4fad.png)](http://gyazo.com/b399a70e72a733ff902b4c57887c4fad)

- download、もしくはhtmlで結果をみてみる。


[![Gyazo](http://i.gyazo.com/27e639e32852a20a3d41196cd501839c.png)](http://gyazo.com/27e639e32852a20a3d41196cd501839c)


```


```

makeblastdb -in ./hg19_chr17/hg19_chr17.fa -dbtype nucl -hash_index

blastdbcmd -db ./hg19_chr17/hg19_chr17.fa -entry all -range 5000000-5000100
```

----