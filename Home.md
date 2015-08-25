==============================================================================

# SpriteStudio Player For Cocos2d-x/CoronaSDK/HTML5 v1.0.0

  Copyright(C) Web Technology Corp. All rights reserved.

==============================================================================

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

## <a name="about_sample">サンプルデータについて

Samples フォルダにプレイヤー別のデータが入っています。
```
Cocos2d-x/
  Cocos2d-x プレイヤー用の再生サンプルです。

  c/    C言語形式で出力したデータのロードと再生を行います。
  ssba/ バイナリ形式で出力したデータのロードと再生を行います。

CoronaSDK/
  CoronaSDK プレイヤー用の再生サンプルです。

HTML5/
  HTML5 プレイヤー用の再生サンプルです。

EditableData/
  各プレイヤーのサンプルで利用しているアニメーションデータの変換元データです。

  ss5_projects/
    OPTPiX SpriteStudio 5 のプロジェクトファイルです。
  ssax/
    ss5_projects 内のプロジェクトからエクスポートしたSSAXファイルです。
    このフォルダ内のSSAXファイルを各コンバータで変換し、利用しています。
```
### ご注意

サンプルデータはすべて v1.0.6 のコンバータで変換したものを利用しています。  
このため、v1.0.6 以外のバージョンのプレイヤーでサンプルデータを再生する場合は、  
該当のバージョンのコンバータで元データを再度変換する必要があります。  
元データは EditableData フォルダ内にあります。  

## Pull Request について
Pull Request は大歓迎です！  
リクエスト送信前にIssue化しておく必要はありません。  
変更内容はコミット時のコメントに記入していただければ十分です。

## <a name="inquiry">お問い合わせ

### <a href="https://github.com/SpriteStudio/SSPlayerForCCH/issues?labels=question" target="_blank">投稿する前にこちらのFAQをご確認ください。</a>
- (重要)投稿した内容について  
投稿した内容は全て一版に公開されますので個人情報や機密情報を記載しないようにご注意ください。  
各プレイヤー、各ツールにはそれぞれのIssueへ投稿してください。

- 質問をIssueへの書き込むにはGitHubのアカウントが必要です。  
アカウントをお持ちでない場合、[こちら](https://git-scm.com/book/ja/v2/GitHub-%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88%E3%81%AE%E6%BA%96%E5%82%99%E3%81%A8%E8%A8%AD%E5%AE%9A)を参考にアカウントを作成してください。

1. [こちら](https://github.com/SpriteStudio/SSPlayerForCCH/issues?state=open)で既に同じ内容の投稿(Issue)が無いかご確認ください。  
 その際にページ左の Labels で対象を絞り込めます。  
 各ラベルの意味は以下の通りです。  
 #### 内容
 - [question] 質問
 - [bug] 不具合
 - [improvement] 改善要望
 - [critical] 致命的なもの

1. 同じ内容の報告があった場合
 - 何か追加情報がある場合はコメントに書いて下さい。

1. 同じ内容の報告がない場合
 - [New Issue]ボタンを押して新規作成して下さい。
 - ページ右の [Add Labels] で該当するラベルを選択して下さい。
 - 概要を Title に記入し、
 - 詳細を Leave a comment に記入して、
 - [Submit new issue] を押して完了です。

## <a name="acknowledgement">謝辞
- CCSpriteBatchNode 対応のコードはL.T.SOFTWARE様よりご提供いただきました。

==============================================================================

株式会社ウェブテクノロジ  
http://www.webtech.co.jp/  
Copyright(C) Web Technology Corp.  

==============================================================================

* SpriteStudio, Web Technologyは、株式会社ウェブテクノロジの登録商標です。
* その他の商品名は各社の登録商標または商標です。