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

## 謝辞
- CCSpriteBatchNode 対応のコードはL.T.SOFTWARE様よりご提供いただきました。
