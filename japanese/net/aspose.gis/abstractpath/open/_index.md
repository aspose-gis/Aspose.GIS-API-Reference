---
title: "AbstractPath.Open"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "AbstractPath メソッド。この AbstractPath をファイルとして開きます。"
type: docs
weight: 120
url: /ja/net/aspose.gis/abstractpath/open/
---
## AbstractPath.Open method

この `AbstractPath` をファイルとして開きます。

```csharp
public abstract Stream Open(FileAccess access)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| アクセス | FileAccess | Stream で実行できる操作のサブセットを指定します。 |

### 戻り値

指定された FileAccess で開かれた Stream。

## 備考

*access* に Write フラグが設定されていて、ファイルが存在しない場合、継承クラスはそれを作成しなければなりません。`AbstractPath` は `Aspose.GIS` によって複数回開くことができます。これは複数のストリームでファイルを独立して読み取るために必要です。結果をキャッシュせず、メソッドが呼び出されるたびに新しい Stream を返すべきです。

### 関連項目

* class [AbstractPath](../)
* namespace [Aspose.Gis](../../abstractpath/)
* assembly [Aspose.GIS](../../../)


