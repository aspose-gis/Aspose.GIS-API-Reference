---
title: "SpatialReferenceSystem.CreateLocal"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "SpatialReferenceSystem メソッド。ローカルの Spatial Reference System を作成します"
type: docs
weight: 370
url: /ja/net/aspose.gis.spatialreferencing/spatialreferencesystem/createlocal/
---
## SpatialReferenceSystem.CreateLocal method

ローカル空間参照系を作成します。

```csharp
public static LocalSpatialReferenceSystem CreateLocal(string name, LocalDatum datum, Unit unit, 
    ICollection<Axis> axises, Identifier identifier = null)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| 名前 | String | SpatialReferenceSystem の名前。 |
| データム | LocalDatum | SRSで使用されるデータム。 |
| 単位 | 単位 | SRS で使用される単位。 |
| 軸 | ICollection`1 | SRS で使用される軸。空であってはなりません |
| 識別子 | 識別子 | SRSに付与される識別子。識別子を付与しても他の SRS パラメータは変更されません。識別子と SRS パラメータの一貫性を確保するかどうかはあなた次第です。 |

### 戻り値

新しいローカル Spatial Reference System。

### 例外

| 例外 | 条件 |
| --- | --- |
| InvalidOperationException | 少なくとも 1 つの軸が必要です。 |
| InvalidOperationException | *axises* は空です。 |
| ArgumentNullException | 任意の引数で、*identifier* を除いて null です。 |

### 関連項目

* class [LocalSpatialReferenceSystem](../../localspatialreferencesystem/)
* class [LocalDatum](../../localdatum/)
* class [Unit](../../unit/)
* class [Axis](../../axis/)
* class [Identifier](../../identifier/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


