---
title: "Extent.GetTransformed"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Extent メソッド。 指定された SpatialReferenceSystem における、この範囲を含む新しい範囲を返します。"
type: docs
weight: 150
url: /ja/net/aspose.gis/extent/gettransformed/
---
## Extent.GetTransformed method

指定された [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) における、この範囲を含む新しい範囲を返します。

```csharp
public Extent GetTransformed(SpatialReferenceSystem targetSrs)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| targetSrs | SpatialReferenceSystem | 変換先の [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)。 |

### 戻り値

この範囲を指定された SRS に変換した結果。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | 引数は `null` です。 |
| NotSupportedException | 指定された SRS への変換はサポートされていません。 |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | 変換に失敗しました。 |
| InvalidOperationException | この範囲の[`SpatialReferenceSystem`](../spatialreferencesystem/)は `null` です。 |

### 関連項目

* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)


