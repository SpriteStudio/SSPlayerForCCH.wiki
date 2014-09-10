SpriteStudio Player for Cocos2d-x/CoronaSDK/HTML5
=================

## 概要

本ソフトウェアは [SpriteStudio](http://www.webtech.co.jp/spritestudio/)から出力された ssax ファイルを Cocos2d-x /
CoronaSDK / HTML5 上で利用するためのコンバータと、コンバータにより出力したデータを再生するためのプレイヤープログラムのパッケージです。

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

## コンバータのビルド手順
  https://github.com/SpriteStudio/SSPlayerForCCH/blob/master/README.md

## ご注意
入力に指定できる SSAX ファイルのバージョンは ver.4 未満のものには対応していません。
