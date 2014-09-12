SpriteStudio Player for Cocos2d-x/CoronaSDK/HTML5
=================

## 概要

本ソフトウェアは [SpriteStudio](http://www.webtech.co.jp/spritestudio/)から出力された ssax ファイルを Cocos2d-x /
CoronaSDK / HTML5 上で利用するためのコンバータと、コンバータにより出力したデータを再生するためのプレイヤープログラムのパッケージです。

## ご注意
- 今後ウェブテクノロジによる本ソフトウェアのアップデートは予定していません。
- コンバータ及びプレイヤーのソースは自由に改変し、ご利用いただいて構いません。
 - ご利用前に[ライセンス](https://github.com/SpriteStudio/SSPlayerForCCH/blob/master/LICENSE)を確認してください。
 - コンバータを改修する場合は、[コンバータのビルド方法](https://github.com/SpriteStudio/SSPlayerForCCH/wiki/%E3%82%B3%E3%83%B3%E3%83%90%E3%83%BC%E3%82%BF%E3%81%AE%E3%83%93%E3%83%AB%E3%83%89%E6%89%8B%E9%A0%86)を参考にしてください。
- Cocos2d-x 用プレイヤーのみ[新しいプレイヤー](https://github.com/SpriteStudio/SpriteStudio5-SDK/wiki/Cocos2dx)を提供しています。  
 こちらはOPTPiX SpriteStudio 5 の新機能に対応しており、今後も継続して更新していきますので、特別な理由がない場合は新しいプレイヤーを利用してください。
- 入力に指定できる SSAX ファイルのバージョンは ver.4 未満のものには対応していません。

## <a name="ss5_to_player">OPTPiX SpriteStudio 5 からの利用手順

1. OPTPiX SpriteStudio 5 の「プロジェクトの設定」→「エクスポート」→「アニメーションデータのフォーマット」を「SSAX」に設定しOKボタンを押します。
1. メニューから「エクスポート」を選択します。
1. 再生させたいアニメーションを選択し、出力先フォルダを指定してOKボタンを押します。
1. 出力された .ssax ファイルを変換します。  
  詳細は[コンバータの使い方](https://github.com/SpriteStudio/SSPlayerForCCH/wiki/%E3%82%B3%E3%83%B3%E3%83%90%E3%83%BC%E3%82%BF%E3%81%AE%E4%BD%BF%E3%81%84%E6%96%B9)をご覧ください。  
  1.で既に SSAX 以外を指定して利用されていた方は[こちら](https://github.com/SpriteStudio/SSPlayerForCCH/wiki/%E3%82%B3%E3%83%B3%E3%83%90%E3%83%BC%E3%82%BF%E3%81%AE%E4%BD%BF%E3%81%84%E6%96%B9#optpix-spritestudio-5-%E3%81%AE%E3%82%A2%E3%83%8B%E3%83%A1%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E3%83%95%E3%82%A9%E3%83%BC%E3%83%9E%E3%83%83%E3%83%88%E3%81%AB%E5%AF%BE%E5%BF%9C%E3%81%97%E3%81%9F%E3%82%AA%E3%83%97%E3%82%B7%E3%83%A7%E3%83%B3)もご覧ください。
1. プレイヤー側で変換したデータを指定し再生します。  
  詳細は下記のうち該当するプレイヤーの説明をご覧ください。
 - [Cocos2d-x](https://github.com/SpriteStudio/SSPlayerForCCH/wiki/HowToUseCocos2dxPlayer)
 - [Corona SDK](https://github.com/SpriteStudio/SSPlayerForCCH/wiki/HowToUseCoronaSDKPlayer)
 - [HTML5](https://github.com/SpriteStudio/SSPlayerForCCH/wiki/HowToUseHTML5Player)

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
