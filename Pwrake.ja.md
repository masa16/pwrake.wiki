**Pwrake** - Rakeの並列分散拡張

## 特徴
* Rakefile を書き換えずに、すべてのタスクを並列実行。 `multitask` は不要。
* 並列に実行する最大プロセス数を指定。
* SSHにより、リモートホスト上で分散実行。
* RubyのオープンクラスによるRakeへの機能拡張であるため、Rakeとの共存が可能。
* Gfarmファイルシステムを用いることにより、高いI/O性能を発揮。

## インストール
ソースコード(tgz/zip)をダウンロードし、サブディレクトリに移って次のコマンドを実行:

    $ ruby setup.rb

あるいは、RubyGems でインストール:

    $ gem install pwrake

## 使い方
### ローカルホストで最大4プロセスで並列実行:

    $ pwrake -j 4

### ローカルホストのコア数を最大プロセス数として並列実行:

    $ pwrake -j

### リモートホストを用いて並列実行：
1. 実行ホスト間で、Rakefileのあるディレクトリを、NFSやGfarmのような分散ファイルシステムで共有する。
2. 次のいずれかの方法で、実行ホストにSSHでパスフレーズなしでログインできるようにする。
  * `ssh-keygen` でパスフレーズを入力せずに作成した鍵を登録する
  * `ssh-add` でエージェントにパスフレーズを登録する
3. 実行ホスト名と使用コア数を、ホストファイルに記述する:

        $ cat hosts
        host1 2
        host2 2

4. オプション `--hostfile` か `-F` でホストファイルを指定して、 `pwrake` を実行:

        $ pwrake --hostfile=hosts

## その他のオプション

    -L, --logfile [FILE]                [Pw] Write log to FILE
        --ssh-opt, --ssh-option OPTION  [Pw] Option passed to SSH
        --pwrake-conf [FILE]            Pwrake configuation file in YAML:

* `pwrake_conf.yaml` : このファイルが当該ディレクトリに存在すれば、これを読んでオプションを設定する。これによりPwrakeオプションをコマンドラインに記述する手間を省くことができる。詳細は...

## Gfarm 関連
* [Gfarm ホームページ](http://datafarm.apgrid.org/index.ja.html)

## Tested Platform
* Ruby 2.2.2
* Rake 10.4.2
* CentOS 6.7

## 謝辞
このソフトウェアは、以下の支援を受けて開発されました。
* JST CREST: 研究領域「ポストペタスケール高性能計算に資するシステムソフトウェア技術の創出」における研究課題「ポストペタスケールデータインテンシブサイエンスのためのシステムソフトウェア」
* 文部科学省の科学技術試験研究委託事業による委託業務： 次世代ＩＴ基盤構築のための研究開発「e-サイエンス実現のためのシステム統合・連携ソフトウェアの研究開発(RENKEI)」