インストール
-----------
TeX/LaTeXはクロスプラットフォームのソフトウェアなので、
Windows, OSX, Linux, BSDなどほとんどのOS上で動きます。
ということで、分かる範囲でTeX/LaTeX（の処理系？）のインストールについて書いていきます。

- OSX
  - [MacTeX](http://qiita.com/hideaki_polisci/items/3afd204449c6cdd995c9)
    便利なツールやよく使うパッケージがついててお得。ただ量がすごい。
  - [BasicTeX](https://github.com/PMOB/study-tex/blob/master/env/basictex.md)
    「MacTeX重いわ」「無駄多いで」という人にはbasicTeX。
    私はこっち使ってます（私が誰か気になったらblameしてね）。
    basicTeXにtlmgrで必要になったパッケージを追加していくスタイル。

- Windows
  - TeXLiveがこっち [TeX Wiki](https://texwiki.texjp.org/?TeX%20Live%2FWindows)
    - こっちが良さそう...(求む情報)
    - 良さそうと思ったけどFullで入れると超遅いので注意
  - こちらで入るのがw32tex [TeXインストーラ](http://www.math.sci.hokudai.ac.jp/~abenori/soft/abtexinst.html)
    - [参考のBlog記事](http://did2memo.net/2012/04/23/easy-latex-install-windows-201204/)
    - w32texはTeXをwindows向けに作ったものだったらけど，今ではTeXLiveのものを取り込むようになったらしい．
    - [wikipedia](https://ja.wikipedia.org/wiki/W32TeX)
- Linux 
```
sudo apt-get update
sudo apt-get install texlive texlive-lang-cjk 
```
ですかね。もしかしたらpopplerが必要かもしれません。

- Linux (マニュアルインストール編)
  - https://wiki.archlinux.org/index.php/User:Ms/TeX_Live_Manual_Installation
  - `/usr/local/texlive`に入るはず．
  - ディストリに左右されないのでぶっちゃけ最安定かもしれません．

- インストールする際の注意点
  - 分からなかったらgoogle先生に聞く
  - きつかったら聞ける人に助けを乞う
  - 泣かない
  - めげない

分からない部分はしっかりググりましょう。ググり方を覚えるのが上達のコツです。