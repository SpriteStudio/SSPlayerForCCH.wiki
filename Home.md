SpriteStudio Player for Cocos2d-x/CoronaSDK/HTML5
=================

## 概要

本ソフトウェアは [SpriteStudio](http://www.webtech.co.jp/spritestudio/)から出力された ssax ファイルを Cocos2d-x /
CoronaSDK / HTML5 上で利用するためのコンバータと、コンバータにより出力したデータを再生するためのプレイヤープログラムのパッケージです。

## ご注意
入力に指定できる SSAX ファイルのバージョンは ver.4 未満のものには対応していません。

## フォルダ構成

```
Converter/
  bin/
    コンバータの実行ファイルが mac win それぞれのサブフォルダに格納されています。

Player/
 コンバータが出力したアニメーションデータをユーザープログラム側で再生するためのソース・ヘッダファイル群です。

Samples/
 サンプルデータとユーザープログラムへの組み込み例です。
```

## Pull Request について
Pull Request は大歓迎です！  
リクエスト送信前にIssue化しておく必要はありません。  
変更内容はコミット時のコメントに記入していただければ十分です。

## コンバータの使い方

```
SSCONV  -i 入力ファイル名1(.ssax)[, 入力ファイル名2...] [参照ファイルリスト(.ssf)] [-o 出力ファイル]

SSCONV には利用するコンバータのファイル名(SsToCocos/SsToCorona/SsToHtml5)が入ります。
利用するコンバータに適宜置き換えてお読み下さい。

●.ssax ファイルについて

SpriteStudio4 で作成したデータを使用する場合、SSAX保存時のオプションで

  □SpriteStudioPlayer for Unity 3D 用の情報を出力する

にチェックを付けた状態で出力して下さい。

OPTPiX SpriteStudio で保存する場合は、SSAX 形式でエクスポートすれば問題ありません。

こうして出力された .ssax ファイルを入力に指定した場合、同ファイル内の
<ImageList> タグに記述された画像ファイルを参照ファイルリストとして利用するため、
後述の .ssf ファイルの指定は不要になります。

●.ssf ファイルについて

  SpriteStudio4 のファイル→ファイルリスト出力で作成できる .ssf ファイルです。
  出力する要素は"イメージ"のみで構いません。

●出力ファイルについて

カレントフォルダに出力されるファイルは以下のようになります。

例）

SsToCocos2d -i test1.ssax test2.ssax -o outfile

とした場合、

outfile.ssba というバイナリファイルが出力されます。
"-o outfile" 部分を省略すると test1.ssba test2.ssba が出力されます。

このファイルの中には参照画像ファイルの配列とアニメーション情報の配列が定義されています。

出力されるファイル形式はコンバータによって異なります。

・SsToCocos2d	.ssba、.c(C言語のソース形式 -c オプション)
・SsToCorona	.lua
・SsToHTML5		.js .json(-j オプション)

※出力ファイルが既存の場合無条件で上書きされます。

●オプション

・エンコードの指定方法

  -e または --encoding オプションで UTF8/UTF8N/SJIS のいずれかを指定します。

・その他

  コマンドプロンプトで SSCONV または、SSCONV --help と入力しEnterを押すことで
  バージョン番号と利用可能なオプションの説明を見ることが出来ます。

●再生方法について

各プレイヤーのドキュメントをお読み下さい。
```


## コンバータのビルド手順
 - [こちらをご覧ください](https://github.com/SpriteStudio/SSPlayerForCCH/wiki/%E3%82%B3%E3%83%B3%E3%83%90%E3%83%BC%E3%82%BF%E3%81%AE%E3%83%93%E3%83%AB%E3%83%89%E6%89%8B%E9%A0%86)

## 謝辞
- CCSpriteBatchNode 対応のコードはL.T.SOFTWARE様よりご提供いただきました。
