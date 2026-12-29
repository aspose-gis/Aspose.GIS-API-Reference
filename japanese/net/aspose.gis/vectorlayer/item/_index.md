---
title: "VectorLayer.Item"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "VectorLayer プロパティ。指定されたインデックスの Feature を取得します"
type: docs
weight: 70
url: /ja/net/aspose.gis/vectorlayer/item/
---
## VectorLayer indexer

指定されたインデックスの [`Feature`](../../feature/) を取得します。

```csharp
public virtual Feature this[int index] { get; }
```

| パラメーター | 説明 |
| --- | --- |
| インデックス | フィーチャのインデックス。 |

### Property Value

この [`Feature`](../../feature/)。

### 例外

| 例外 | 条件 |
| --- | --- |
| InvalidOperationException | レイヤーが書き込み専用で開かれている場合にスローされます。 |
| ArgumentOutOfRangeException | インデックスが範囲外です。 |
| [GisException](../../gisexception/) | ファイルからフィーチャを読み取る際のエラーです。 |
| IOException | I/O エラーが発生しました。 |

### 関連項目

* class [Feature](../../feature/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


