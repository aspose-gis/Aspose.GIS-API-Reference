---
title: "AbstractPath.Location"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "AbstractPath プロパティ。この AbstractPath の場所の文字列表現を取得します。"
type: docs
weight: 30
url: /ja/net/aspose.gis/abstractpath/location/
---
## AbstractPath.Location property

`AbstractPath` の場所の文字列表現を取得します。

```csharp
public abstract string Location { get; }
```

## 備考

`Location` が同じである任意の二つの [`AbstractPath`](../) は同じファイルまたはディレクトリを指します。文字列表現はディレクトリ階層を区切るために [`Separator`](../separator/) を使用しなければなりません。例として、ローカルファイルシステムでは場所はファイルシステムパスであり、Azure Blob ではコンテナ内の Blob へのパスになることがあります。

### 関連項目

* class [AbstractPath](../)
* namespace [Aspose.Gis](../../abstractpath/)
* assembly [Aspose.GIS](../../../)


