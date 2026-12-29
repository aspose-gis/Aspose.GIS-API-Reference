---
title: "SpatialReferenceSystemTransformation.SpatialReferenceSystemTransformation"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "SpatialReferenceSystemTransformation コンストラクタ。新しいインスタンスを作成します。"
type: docs
weight: 10
url: /ja/net/aspose.gis.spatialreferencing/spatialreferencesystemtransformation/spatialreferencesystemtransformation/
---
## SpatialReferenceSystemTransformation constructor

新しいインスタンスを作成します。

```csharp
public SpatialReferenceSystemTransformation(SpatialReferenceSystem sourceSrs, 
    SpatialReferenceSystem targetSrs)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| sourceSrs | SpatialReferenceSystem | ソース [`SpatialReferenceSystem`](../../spatialreferencesystem/)。 |
| targetSrs | SpatialReferenceSystem | ターゲット [`SpatialReferenceSystem`](../../spatialreferencesystem/)。 |

### 例外

| 例外 | 条件 |
| --- | --- |
| NotSupportedException | 指定された空間参照系間の変換はサポートされていません。 |
| [TransformationException](../../transformationexception/) | SRS 内のパラメータが誤っているため、変換の作成に失敗しました。 |

### 関連項目

* class [SpatialReferenceSystem](../../spatialreferencesystem/)
* class [SpatialReferenceSystemTransformation](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystemtransformation/)
* assembly [Aspose.GIS](../../../)


