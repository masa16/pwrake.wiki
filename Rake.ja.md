## Rakeとは
Rubyで実装された、UNIX Make に似たビルドツールです。
Ruby 1.9以降はRuby本体に付属されており、Rubyがインストールしていれば追加のインストールは不要です。

Makefileと同様、Rakeにおけるタスク定義ファイルの名前はRakefileです。
Rakeは起動すると、カレントディレクトリのRakefileをloadして実行ます。
つまりRakefileはRubyスクリプトなのですが、デザインの工夫によって、プログラムというよりはタスク定義に見えるように記述できます。
このようなRakefileの特徴は、内部DSL (Internal Domain Specific Language)と呼ばれています。
Makeやantと異なり、内部DSLであるRakefileでは、Rubyのプログラミングやライブラリをフルに活用できます。
この特徴によってRakeは強力なツールであると言われており、これまで使われ続けています。

## Rake sites
* [GitHub](https://github.com/ruby/rake)
* [RubyForge](http://rake.rubyforge.org/)
* [Ruby 2.3.0 リファレンスマニュアル](http://docs.ruby-lang.org/ja/2.3.0/library/rake.html)
* [Using the Rake Build Language - Martin Fowler](http://martinfowler.com/articles/rake.html)

## Rakefileの書き方（日本語）
* http://www2s.biglobe.ne.jp/~idesaku/sss/tech/rake/
* http://shakenbu.org/yanagi/d/?date=20050214
* http://d.hatena.ne.jp/ke-k/20080210
  pathmapの使い方
