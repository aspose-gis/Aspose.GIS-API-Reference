---
title: "VectorLayer.FindIndex"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "VectorLayer メソッド。条件に従って Feature のインデックスを検索します。"
type: docs
weight: 140
url: /ja/net/aspose.gis/vectorlayer/findindex/
---
## VectorLayer.FindIndex method

条件に従って [`Feature`](../../feature/) のインデックスを検索しています。

```csharp
public virtual int FindIndex(Func<Feature, bool> match)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| 一致 | Func`2 | 検索用の述語。 |

### 戻り値

条件 *match* に一致する最初の [`Feature`](../../feature/) のゼロベースインデックス（見つかった場合）；それ以外の場合は -1。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | 述語が `null` の場合。 |

### 関連項目

* class [Feature](../../feature/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


