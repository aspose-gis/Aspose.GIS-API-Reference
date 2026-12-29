---
title: "SpatialReferenceSystem.CreateVertical"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "SpatialReferenceSystem メソッド。垂直 SRS を作成します"
type: docs
weight: 390
url: /ja/net/aspose.gis.spatialreferencing/spatialreferencesystem/createvertical/
---
## SpatialReferenceSystem.CreateVertical method

垂直 SRS を作成します。

```csharp
public static VerticalSpatialReferenceSystem CreateVertical(string name, 
    VerticalDatum verticalDatum, Unit verticalUnit = null, Axis verticalAxis = null, 
    Identifier identifier = null)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| 名前 | String | SRS の名前。`null` の場合。 |
| verticalDatum | VerticalDatum | SRSで使用されるデータム。 |
| verticalUnit | Unit | SRSで使用される単位。`null` の場合、[`Meter`](../../unit/meter/) が使用されます。 |
| verticalAxis | 軸 | SRSで使用される、\"up\" または \"down\" 方向の軸。`null` の場合、up 方向の軸が使用されます。 |
| 識別子 | 識別子 | SRSに付与される識別子。識別子を付与しても他の SRS パラメータは変更されません。識別子と SRS パラメータの一貫性を確保するかどうかはあなた次第です。 |

### 戻り値

新しい垂直 SRS。

### 例外

| 例外 | 条件 |
| --- | --- |
| InvalidOperationException | *verticalAxis* の方向が up でも down でもありません。 |
| ArgumentNullException | 必須パラメータのいくつかが null です。 |

### 関連項目

* class [VerticalSpatialReferenceSystem](../../verticalspatialreferencesystem/)
* class [VerticalDatum](../../verticaldatum/)
* class [Unit](../../unit/)
* class [Axis](../../axis/)
* class [Identifier](../../identifier/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


