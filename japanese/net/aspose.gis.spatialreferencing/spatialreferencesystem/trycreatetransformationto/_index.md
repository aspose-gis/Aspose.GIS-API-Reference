---
title: "SpatialReferenceSystem.TryCreateTransformationTo"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "SpatialReferenceSystem メソッド。この SpatialReferenceSystem から別の SpatialReferenceSystem への変換を作成します"
type: docs
weight: 230
url: /ja/net/aspose.gis.spatialreferencing/spatialreferencesystem/trycreatetransformationto/
---
## SpatialReferenceSystem.TryCreateTransformationTo method

この `SpatialReferenceSystem` から別の `SpatialReferenceSystem` への変換を作成します。

```csharp
public bool TryCreateTransformationTo(SpatialReferenceSystem targetSrs, 
    out SpatialReferenceSystemTransformation value)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| targetSrs | SpatialReferenceSystem | 別の `SpatialReferenceSystem`。 |
| 値 | SpatialReferenceSystemTransformation& | このメソッドが `true` を返す場合、変換が含まれます。そうでない場合は `null` が含まれます。 |

### 戻り値

この `SpatialReferenceSystem` から別の `SpatialReferenceSystem` への変換。

変換が正常に作成された場合は `true`、それ以外は `false`。

### 関連項目

* method [CreateTransformationTo](../createtransformationto/)
* class [SpatialReferenceSystemTransformation](../../spatialreferencesystemtransformation/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


