---
title: "VectorLayer.ReplaceAt"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "VectorLayer メソッド。指定されたインデックスの Feature を置き換えます"
type: docs
weight: 190
url: /ja/net/aspose.gis/vectorlayer/replaceat/
---
## VectorLayer.ReplaceAt method

指定されたインデックスの [`Feature`](../../feature/) を置き換えます。

```csharp
public virtual void ReplaceAt(int index, Feature feature)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| インデックス | Int32 | フィーチャのインデックス。 |
| feature | Feature | 設定する機能。 |

### 例外

| 例外 | 条件 |
| --- | --- |
| InvalidOperationException | レイヤーが編集可能でない場合にスローされます。 |
| ArgumentOutOfRangeException | インデックスが範囲外です。 |
| IOException | I/O エラーが発生しました。 |

### 関連項目

* class [Feature](../../feature/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


