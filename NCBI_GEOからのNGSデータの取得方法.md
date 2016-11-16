## 2. ChIP-seqデータのGEOからの取得方法  
論文から、GSEナンバーをcheck。GEOから検索します。
今回は、SoufiらのiPS細胞に関する2012年の論文（Facilitators and Impediments of the Pluripotency Reprogramming Factors' Initial Engagement with the Genome）から**Oct4のChIP-seqデータに興味をもった**と仮定して、データを取得してみましょう。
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

従って、iPS細胞のOct4に関連するChIP-seqデータが欲しいという漠然とした検索対象でGEOから探すよりも、論文を読んで、研究デザインに基づいて情報を抽出する方が確実な再解析できると思います。もちろん、データ先導的な解析をしたい場合は、前者のような方法も有効ですがその場合はもう少し自動的にデータをフィルタリングするなどの工夫を行って、大量のデータを取得する方が望ましいでしょう。

---
### GEOからのダウンロード  

ここではGEOの使い方をお話しいたしますが、実際にダウンロードして解析するのは、他のテストデータになります。NGSデータなどのリポジトリのデータは、  
>  GSEナンバー => GSMナンバー => SRX => SRRナンバー (NGSデータの固有番号)

という、ある研究 -> 個々のデータのGEO登録ナンバー =>NGSファイルという階層で構成されています。



[![Gyazo](http://i.gyazo.com/399f7e974b66187a22b4a8f9c4835614.png)](http://gyazo.com/399f7e974b66187a22b4a8f9c4835614)

URL下段には、Download familyや、Supplemental filesとして色々なデータが登録されています。
先にsupplemental filesをみてみると、

- SRP/SRP011/SRP011557		(ftp)	SRA Study
- GSE36570_All_48hrs_MTFBRs.bed.gz	1.9 Mb	(ftp)(http) BED
- GSE36570_DBRs.bed.gz	2.9 Kb	(ftp)(http) BED
- GSE36570_RAW.tar	3.4 Gb	(http)(custom)TAR (of BED, BW)

これらのファイルは、生データ(NGSデータ)をグループとしてftpに置いてあるものや、NGS解析の過程でなんらかの処理がなされたファイル(processed data、ここではBEDファイル)が登録されています。Processed dataは、どんなデータ形式をGEOに置くかは**特に取り決めがあるわけではない**データで、登録者が論文に報告する際に要求されたデータや解析に使用したデータです。つまりエントリーごとに、置かれているデータもそのファイル形式も違います。

１サンプルのダウンロードの場合はDownload familyからが便利です。この項目には、サンプル毎にリンクと**そのサンプルの研究における名前**が書かれてあり、大変便利です。**GSMナンバーをクリック**し、次のページの下段にある**SRXナンバー**をクリックすればダウンロードすることができます。

## 捕捉: その他のダウンロード方法

1. wgetを利用する  
wget というコマンドがインストールされていれば、次のコマンドでダウンロードすることができます。SRRナンバーのURLをコピー (wget利用する、NCBI toolkitを使う)しておき、次のようにコマンドを実行します。

> wget -nd ftp://ftp-trace.ncbi.nlm.nih.gov/sra/sra-instant/reads/ByExp/sra/SRX%2FSRX130%2FSRX130060/SRR445816/SRR445816.sra

ダウンロード後に、sraファイルを解凍するには。

> fastq-dump　SRR445816.sra 

2. SRRナンバーを使って、fastq-dump -Aを利用する (NCBI toolkitを使う)  

NCBI toolkitを使ったダウンロード方法です。sraファイルをダウンロードしつつ解凍もしてくれます。wgetを使うよりも便利ですね。

> fastq-dump -A SRR445816.sra


# GEO以外のデータベース

## [DRA](http://trace.ddbj.nig.ac.jp/dra/index.html)

 - fastqでデータが保持されているので、sraからの変換が要らない。
 - GEOのsraデータが破損している場合などにこちらのfastqファイルは破損していなかったなどの経験あり。

[![Gyazo](http://i.gyazo.com/e130aac29f4729340ed08fc911e2c282.png)](http://gyazo.com/e130aac29f4729340ed08fc911e2c282)
- GSEナンバーを入れるときは、keywordのところへ
- fastqが保持されているので解析しやすい。

[![Gyazo](http://i.gyazo.com/f141f2180911bdcd0c45a9c6ce033ec4.png)](http://gyazo.com/f141f2180911bdcd0c45a9c6ce033ec4)

## [ENA](http://www.ebi.ac.uk/ena)

 - DRAと同様にfastqファイルを保持してくれている。
 - DRAがメンテナンス中のときはこちらを使う事も。
