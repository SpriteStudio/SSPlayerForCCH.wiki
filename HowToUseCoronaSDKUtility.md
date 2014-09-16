## Corona SDK 用ユーティリティ

Utilities/Corona SDK フォルダの中にあります。

### lua2json

SsToCorona -m -n オプション付きで変換されたモジュール化 lua ファイルを json 形式に変換するコンバータのサンプルです。

#### 要件

lua のランタイム

#### 使い方
```
lua52 ssdata2json.lua <入力ファイル(.lua)> <出力ファイル(.json)>
```

入力ファイルの拡張子は省略可能です。

#### サンプル

- sample_load_json  
 変換した json ファイルを動的に読み込み使用するサンプルです。

- sapmle_load_lua_module  
 モジュール化した lua ファイルを動的に読み込み使用するサンプルです。

