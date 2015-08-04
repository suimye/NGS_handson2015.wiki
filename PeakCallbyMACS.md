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
	1. chr	染色体番号		
	2. start	ピークの開始	
	3. end	ピークの終了位置		
	4. length	ピーク領域の長さ
	5. summit	ピークの頂点の開始位置からの相対位置
	6. tags	ピーク領域のタグ数
        7. -10*LOG10(pvalue)
        8. fold_enrichment	基準からの倍差
        9. FDR(％)	％表示したFDR値

2. negative_peaks.xls
3. peaks.bed

**Rを使ってtag-shift peakのモデルの具合をcheckする**

```
R --vanilla < Oct4_before_model.r
```


[![Gyazo](http://i.gyazo.com/ab8c847487de702db9e89ef8bf04e8e2.png)](http://gyazo.com/ab8c847487de702db9e89ef8bf04e8e2)


###良いPeakを拾って、詳細な解析のための下準備をする

**Peak.bedの概要**
1. 染色体番号
2. 開始座標
3. 終了座標	
4. Peak ID
5. スコア

```

```

----