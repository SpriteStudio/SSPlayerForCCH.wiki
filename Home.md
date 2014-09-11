SpriteStudio Player for Cocos2d-x/CoronaSDK/HTML5
=================

## 概要

本ソフトウェアは [SpriteStudio](http://www.webtech.co.jp/spritestudio/)から出力された ssax ファイルを Cocos2d-x /
CoronaSDK / HTML5 上で利用するためのコンバータと、コンバータにより出力したデータを再生するためのプレイヤープログラムのパッケージです。

## ご注意
- 今後ウェブテクノロジによる本ソフトウェアのアップデートは予定していません。
- コンバータ及びプレイヤーのソースは自由に改変し、ご利用いただいて構いません。
 - [ライセンス](https://github.com/SpriteStudio/SSPlayerForCCH/blob/master/LICENSE)を確認してください。
 - コンバータを改修する場合は、[コンバータのビルド方法](https://github.com/SpriteStudio/SSPlayerForCCH/wiki/%E3%82%B3%E3%83%B3%E3%83%90%E3%83%BC%E3%82%BF%E3%81%AE%E3%83%93%E3%83%AB%E3%83%89%E6%89%8B%E9%A0%86)を参考にしてください。
- Cocos2d-x 用プレイヤーのみ[新しいプレイヤー](https://github.com/SpriteStudio/SpriteStudio5-SDK/wiki/Cocos2dx)を提供しています。  
 こちらは今後も継続して更新していきますので、特別な理由がない場合は新しいプレイヤーの利用をお勧めしています。
- 入力に指定できる SSAX ファイルのバージョンは ver.4 未満のものには対応していません。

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
