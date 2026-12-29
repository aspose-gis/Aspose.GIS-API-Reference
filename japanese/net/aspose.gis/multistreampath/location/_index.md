---
title: "MultiStreamPath.Location"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "MultiStreamPath プロパティ。この AbstractPath の位置を表す文字列を取得します。"
type: docs
weight: 20
url: /ja/net/aspose.gis/multistreampath/location/
---
## MultiStreamPath.Location property

`AbstractPath` の場所の文字列表現を取得します。

```csharp
public override string Location { get; }
```

## 備考

等しい `Location` を持つ任意の二つの [`AbstractPath`](../../abstractpath/) は同じファイルまたはディレクトリを指します。文字列表現はディレクトリ階層を区切るために [`Separator`](../separator/) を使用しなければなりません。例として、ローカルファイルシステムでは location はファイルシステムパスであり、Azure Blob では blob コンテナ内の blob へのパスになることがあります。

### 関連項目

* class [MultiStreamPath](../)
* namespace [Aspose.Gis](../../multistreampath/)
* assembly [Aspose.GIS](../../../)


