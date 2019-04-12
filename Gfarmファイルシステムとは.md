計算機クラスタの各ノードのローカルストレージを利用して構築するオープンソースの分散ファイルシステムである

## リンク

* [Gfarmファイルシステムのサイト](http://oss-tsukuba.org/software/gfarm)
  * GfarmをサポートするNPO法人つくばOSS技術支援センターのサイト。インストール方法など
* [Gfarm@SourceForge](http://sourceforge.net/projects/gfarm/)
  * [Gfarmメーリングリスト](http://sourceforge.net/p/gfarm/mailman/)
* [Think IT連載 - ファイル共有とグリッド技術](https://thinkit.co.jp/series/4547)
  * [データ共有基盤JLDGとは](https://thinkit.co.jp/article/756/1)
  * [広域ファイルシステム、Gfarm](https://thinkit.co.jp/article/772/1)
  * [Gfarm広域ファイルシステムの設定と利用](https://thinkit.co.jp/article/791/1)
  * [広域ファイル共有の性能評価と事例](https://thinkit.co.jp/article/817/1)
* [Gfarm@ベストシステムズ](http://www.bestsystems.co.jp/solutions/filesystems/gfarm.html)
* [Gfarm@創夢](http://www.soum.co.jp/misc/takuya/gfarm/index.html)
  * [Gfarmとは](http://www.soum.co.jp/misc/takuya/gfarm/1.html)

## 論文

* [Osamu Tatebe, Kohei Hiraga, Noriyuki Soda, "Gfarm Grid File System", New Generation Computing, July 2010, Volume 28, Issue 3, pp 257-275](http://link.springer.com/article/10.1007/s00354-009-0089-5)
* [建部修見, 曽田哲之, “広域分散ファイルシステムGfarm v2の実装と評価,” 情報処理学会研究報告 2007-HPC-113, 2007, pp. 7–12.](http://id.nii.ac.jp/1001/00028735/)
* [建部 修見, 曽田 哲之, 関口 智嗣, “広域仮想ファイルシステムGfarm v2の設計と実装,” 情報処理学会研究報告 2004-HPC-99, 2004, vol. 2004, no. 81, pp. 145–150.](http://id.nii.ac.jp/1001/00029088/)

## Gfarmファイルシステムの概要

![Gfarmファイルシステムの概要](images/Gfarm-overlook.png)

* メタデータサーバ (MDS)
  * Gfarmファイルシステム全体を管理する計算機サーバ。マスター1台またはマスター＋スレーブを設置する。
  * デーモン名: gfmd
  * ファイルシステムの情報を、PostgreSQLまたはLDAPに保存して管理する。
* ファイルシステムノード (FSN)
  * ファイルの実体を保存する計算機のこと。多数の計算機を用いて分散させることが可能。
  * デーモン名: gfsd
  * Gfarmファイルを保存するスプールとして、ローカルストレージに設定したExt4などのファイルシステムのディレクトリを指定する。
* クライアント
  * Gfarmファイルシステムにアクセスする計算機のこと。
  * gfls など、Gfarmファイルシステムにアクセスするコマンド群が用意されている。
  * gfarm2fs は、FUSEの仕組みを利用して、ユーザごとに Gfarmファイルシステムをマウントするコマンドである。これにより ls などのコマンド、C言語の stdio など、標準のI/O操作が可能である。

（これらの役割を1台の計算機が兼ねることも可能）

## Gfarmを使うメリット

* 耐障害性
  * ファイルを複数のノードに自動複製しておけば、ファイルシステムノードがストレージだけでなく計算機ごと1台故障しても、運用を継続できる。
  * メタデータサーバのスレーブを設置しておけば、マスターが故障しても、スレーブに切り替えて運用を継続できる。
* スケールする並列書込み性能、並列読出し性能
  * NFSのファイルを並列に読み書きする場合、合計の転送速度（バイト/秒）はそのストレージの性能を超えることができず、結果的に個々のアクセス性能が低下する。
  * Gfarmファイルシステムのファイルを並列に読み書きする場合、アクセスがファイルシステムノードに分散していれば、台数を増やすことにより合計の転送速度を上げることが可能。（スケールアウト型のファイルシステム）
  * さらに、あるプロセスがあるファイルを読み書きする場合、プロセス実行ノードとファイル保存ノードが一致していれば、ネットワークを経由しないローカルアクセスとなり、スケールアウトの効果がより大きくなる。このようなスケジューリングを行うためのツールとしてPwrakeがある。
* 遠隔地間のファイル共有
  * インターネットを経由した遠隔地のクラスタにまたがって Gfarmファイルシステムを設置することにより、遠隔地間でのファイルの共有が可能。
* ユーザ権限でファイルシステムを構築可能 （[構築方法](http://oss-tsukuba.org/gfarm/share/doc/gfarm/SETUP.private.ja)）
  * ルート権限がないクラスタでも、ローカルストレージに書き込み権限があれば、Gfarmファイルシステムの構築が可能。
  * 使い方に慣れるための試用、性能試験などの時に便利。

## 注意事項

* ネット上で Gfarm version 1 の情報を見かけることがあるが、現在の Gfarm version 2 （2007年11月～）とは仕組みが異なり、当てはまらない場合がある。
* Gfarmの昔のウェブサイト datafarm.apgrid.org は、2015年に閉鎖された。