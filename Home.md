==============================================================================

# SpriteStudio Player For Cocos2d-x/CoronaSDK/HTML5 v1.0.7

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
- 入力に指定できる SSAX ファイルのバージョンは ver.4 未満のものには対応していません。  

### 使用できるアトリビュートはSpriteStudio4と同等になります。  インスタンスパーツ、エフェクトパーツの出力には対応しておりませんのでご注意ください。  

## OPTPiX SpriteStudio 5 対応プレイヤーについて
OPTPiX SpriteStudio 5 の機能に対応したプレイヤーライブラリは[ホームページ内のOPTPiX ヘルプセンター](http://www.webtech.co.jp/help/ja/spritestudio/download/forprogrammer/)に掲載されておりますSS5Player for ～となります。  
 こちらは新機能の対応等、今後も継続して更新していきますので、特別な理由がない場合は新しいプレイヤーを利用してください。

## <a name="ss5_to_player">OPTPiX SpriteStudio 5 からの利用手順

1. OPTPiX SpriteStudio 5 の「プロジェクトの設定」→「互換性」→「再生対象のプラットフォーム」にてご利用のプレイヤー(SSP for Cocos2d-x/Corona SDK/HTML5 のいずれか)を選択し、プレイヤーが対応していない機能を抑制します。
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

### <a href="https://github.com/SpriteStudio/SSPlayerForCCH/issues" target="_blank">まずこちらのリンクからIssuesページを開き過去に投稿されたFAQをご確認ください。</a>
<a href="https://github.com/SpriteStudio/SSPlayerForCCH/labels/question" target="_blank">Issuesページの質問だけ表示する場合はこちら</a>  
<a href="https://github.com/SpriteStudio/SSPlayerForCCH/labels/bug" target="_blank">Issuesページの不具合だけ表示する場合はこちら</a>  
<a href="https://github.com/SpriteStudio/SSPlayerForCCH/labels/request" target="_blank">Issuesページの要望だけ表示する場合はこちら</a>  
同じ内容の質問があった場合、何か追加情報がある場合はコメントに書いて下さい。  

### 質問、不具合、要望を投稿する方法
- **投稿前に必ずお読みください**  
  - (重要)投稿した内容について  
投稿した内容は全て一般に公開されますので個人情報や機密情報を記載しないようにご注意ください。  
  - 質問をIssueへの書き込むにはGitHubのアカウントが必要です。  
アカウントをお持ちでない場合、[こちらのGitHubチュートリアル](https://git-scm.com/book/ja/v2/GitHub-%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88%E3%81%AE%E6%BA%96%E5%82%99%E3%81%A8%E8%A8%AD%E5%AE%9A)を参考にアカウントを作成してください。
  - 別のプレイヤー、別のツールの質問は<a href="http://www.webtech.co.jp/help/ja/spritestudio/inquiries/" target="_blank">それぞれのページ</a>へ投稿してください。

- 投稿する  
Title欄に先頭にバージョン番号をvX.X.Xとつけて概要を記入し、Leave a comment に詳細を記入します。  
[Submit new issue] ボタンを押して完了です。後ほど担当者が確認しコメントいたします。  
  - <a href="https://github.com/SpriteStudio/SSPlayerForCCH/issues/" target="_blank">こちらのリンクからIssuesページを開き</a>緑の[New Issue]ボタンを押すと投稿フォームが開きます。  
![New Issueボタン](https://raw.githubusercontent.com/wiki/SpriteStudio/SpriteStudio5-SDK/image/newissue.png)

- 再現データの添付が必要な場合  
  - ウェブテクノロジの専用メールアドレス `github-spritestudio@webtech.co.jp` に添付して送付してください。  
 - <a href="mailto:github-spritestudio@webtech.co.jp?subject=[SSPlayerForCCH]Inquiry&body=Issue%20のURL:%0d%0a※issue投稿後のURLをコピーペーストして下さい。">クリックするとメーラーが起動します。</a>  
 - **※送信する前に宛先が上記アドレスと相違ないかご確認ください。**
 - **※重要なデータを含んでいる場合は、.zip を暗号化し、パスワードは別途お知らせください。**

## <a name="acknowledgement">謝辞
- CCSpriteBatchNode 対応のコードはL.T.SOFTWARE様よりご提供いただきました。

==============================================================================

株式会社ウェブテクノロジ  
http://www.webtech.co.jp/  
Copyright(C) Web Technology Corp.  

==============================================================================

* SpriteStudio, Web Technologyは、株式会社ウェブテクノロジの登録商標です。
* その他の商品名は各社の登録商標または商標です。