## Rakeとは
UNIX Make に似たビルドツールであり、Rubyで実装されています。
Ruby 1.9以降はRuby本体に含まれており、RubyがインストールされていればすぐにRakeを使うことができます。

Rakeでは、Makefileにならって、タスク定義をRakefileというファイルに記述します。
Rakeは起動すると、カレントディレクトリのRakefileをloadして実行ます。
つまりRakefileはRubyスクリプトなのですが、工夫された仕様によって、
プログラムというよりはタスク定義に見えるように記述できます。
このようなRakefileの特徴は、内部DSL (Internal Domain Specific Language)と呼ばれています。
Makeやantと異なり、RakeではRakefileの中でRubyの機能をどれでも使うことができ、
このことがRakeが強力なツールであると言われる理由です。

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
