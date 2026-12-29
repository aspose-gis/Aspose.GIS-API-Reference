---
title: "SpatialReferenceSystem.IsEquivalent"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "SpatialReferenceSystem メソッド。この SRS が他の SRS と等価かどうかを検出します。"
type: docs
weight: 220
url: /ja/net/aspose.gis.spatialreferencing/spatialreferencesystem/isequivalent/
---
## IsEquivalent(SpatialReferenceSystem)

この SRS が他の SRS と等価かどうかを検出します。

```csharp
public virtual bool IsEquivalent(SpatialReferenceSystem other)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| 他 | SpatialReferenceSystem | 他の SRS。 |

### 戻り値

bool 値。この SRS が他の SRS と等価かどうかを示します。

### 関連項目

* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)

---

## IsEquivalent(SpatialReferenceSystem, SpatialReferenceSystem)

2 つの SRS が等価かどうかを判断します。等価な SRS の同じ座標は地球上の同じ場所を指します。等価な SRS の一部パラメータは異なる場合があります。例として [`Name`](../../identifiableobject/name/) があります。

```csharp
public static bool IsEquivalent(SpatialReferenceSystem srs1, SpatialReferenceSystem srs2)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| srs1 | SpatialReferenceSystem | 最初の SRS。 |
| srs2 | SpatialReferenceSystem | 2 番目の SRS。 |

### 戻り値

bool 値で、2 つの SRS が等価かどうかを示します。

### 関連項目

* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


