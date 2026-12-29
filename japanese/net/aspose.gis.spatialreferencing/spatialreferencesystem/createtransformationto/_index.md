---
title: "SpatialReferenceSystem.CreateTransformationTo"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "SpatialReferenceSystem メソッド。この SpatialReferenceSystem から別の SpatialReferenceSystem への変換を作成します"
type: docs
weight: 180
url: /ja/net/aspose.gis.spatialreferencing/spatialreferencesystem/createtransformationto/
---
## SpatialReferenceSystem.CreateTransformationTo method

この `SpatialReferenceSystem` から別の `SpatialReferenceSystem` への変換を作成します。

```csharp
public SpatialReferenceSystemTransformation CreateTransformationTo(SpatialReferenceSystem targetSrs)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| targetSrs | SpatialReferenceSystem | 別の `SpatialReferenceSystem`。 |

### 戻り値

この `SpatialReferenceSystem` から別の `SpatialReferenceSystem` への変換。

### 例外

| 例外 | 条件 |
| --- | --- |
| NotSupportedException | この `SpatialReferenceSystem` と引数との間の変換はサポートされていません。これは、投影のいずれかがサポートされていないか、システムのいずれかが [`VerticalSpatialReferenceSystem`](../../verticalspatialreferencesystem/) または [`LocalSpatialReferenceSystem`](../../localspatialreferencesystem/) であるために発生する可能性があります。 |
| [TransformationException](../../transformationexception/) | `SpatialReferenceSystem` 内のパラメータが誤っているため、変換の作成に失敗しました。 |

### 関連項目

* method [TryCreateTransformationTo](../trycreatetransformationto/)
* class [SpatialReferenceSystemTransformation](../../spatialreferencesystemtransformation/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


