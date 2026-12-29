---
title: "SpatialReferenceSystem.CreateFromWkt"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "SpatialReferenceSystem メソッド。WKT（WellKnown Text）文字列に基づいて新しい SpatialReferenceSystem を作成します。"
type: docs
weight: 20
url: /ja/net/aspose.gis.spatialreferencing/spatialreferencesystem/createfromwkt/
---
## SpatialReferenceSystem.CreateFromWkt method

WKT（Well-Known Text）文字列に基づいて新しい `SpatialReferenceSystem` を作成します。

```csharp
public static SpatialReferenceSystem CreateFromWkt(string wkt)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| wkt | String | WKT 文字列。 |

### 戻り値

新しい `SpatialReferenceSystem`。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | 引数は `null` です。 |
| FormatException | wkt 値の階層、順序またはタイプが間違っています。 |
| NotSupportedException | WKT ルート要素はサポートされていません（例として FITTED_CS です）。 |

### 関連項目

* method [TryCreateFromWkt](../trycreatefromwkt/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


