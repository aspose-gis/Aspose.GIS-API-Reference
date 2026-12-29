---
title: "SpatialReferenceSystem.CreateCompound"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "SpatialReferenceSystem メソッド。複合 SRS を作成します"
type: docs
weight: 340
url: /ja/net/aspose.gis.spatialreferencing/spatialreferencesystem/createcompound/
---
## SpatialReferenceSystem.CreateCompound method

複合 SRS を作成します。

```csharp
public static CompoundSpatialReferenceSystem CreateCompound(string name, 
    SpatialReferenceSystem head, SpatialReferenceSystem tail, Identifier identifier = null)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| 名前 | String | 新しい SRS の名前。 |
| head | SpatialReferenceSystem | 新しい SRS のヘッド SRS。 |
| tail | SpatialReferenceSystem | 新しい SRS のテイル SRS。 |
| 識別子 | 識別子 | SRSに付与される識別子。識別子を付与しても他の SRS パラメータは変更されません。識別子と SRS パラメータの一貫性を確保するかどうかはあなた次第です。 |

### 戻り値

新しい複合 SRS。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | *identifier* 以外のすべての引数は `null` です。 |
| InvalidOperationException | *head* または *tail* はそれ自体が複合 SRS です。 |

### 関連項目

* class [CompoundSpatialReferenceSystem](../../compoundspatialreferencesystem/)
* class [Identifier](../../identifier/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


