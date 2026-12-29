---
title: "GeographicDatum.GeographicDatum"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "GeographicDatum コンストラクタ。 新しいインスタンスを作成します"
type: docs
weight: 10
url: /ja/net/aspose.gis.spatialreferencing/geographicdatum/geographicdatum/
---
## GeographicDatum constructor

新しいインスタンスを作成します。

```csharp
public GeographicDatum(string name, Ellipsoid ellipsoid, 
    BursaWolfParameters toWgs84Parameters = null, Identifier identifier = null)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| 名前 | String | このデータムの名前。 |
| 楕円体 | Ellipsoid | このデータムの楕円体。 null にできません。 |
| toWgs84Parameters | BursaWolfParameters | このデータムの座標を WGS84 データムの座標に変換するために bursa wolf 式に与えることができるパラメータ。 このデータムが WGS84 に近く変換が不要な場合、すべての値を 0 に設定した bursa wolf パラメータを渡します。 null の場合、ToWgs84 は [`IsNull`](../../bursawolfparameters/isnull/) パラメータに設定されます。 |
| 識別子 | 識別子 | このデータムの識別子。 |

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | 楕円体が null です。 |

### 関連項目

* class [Ellipsoid](../../ellipsoid/)
* class [BursaWolfParameters](../../bursawolfparameters/)
* class [Identifier](../../identifier/)
* class [GeographicDatum](../)
* namespace [Aspose.Gis.SpatialReferencing](../../geographicdatum/)
* assembly [Aspose.GIS](../../../)


