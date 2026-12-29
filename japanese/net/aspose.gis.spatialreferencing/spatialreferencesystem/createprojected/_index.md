---
title: "SpatialReferenceSystem.CreateProjected"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "SpatialReferenceSystem メソッド。カスタム パラメータから投影 SRS を作成します"
type: docs
weight: 380
url: /ja/net/aspose.gis.spatialreferencing/spatialreferencesystem/createprojected/
---
## SpatialReferenceSystem.CreateProjected method

カスタムパラメータから投影 SRS を作成します。

```csharp
public static ProjectedSpatialReferenceSystem CreateProjected(
    ProjectedSpatialReferenceSystemParameters parameters, Identifier identifier = null)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| パラメータ | ProjectedSpatialReferenceSystemParameters | 作成元のパラメータ。 |
| 識別子 | 識別子 | SRSに付与される識別子。識別子を付与しても他の SRS パラメータは変更されません。識別子と SRS パラメータの一貫性を確保するかどうかはあなた次第です。 |

### 戻り値

新しい投影 SRS。

### 例外

| 例外 | 条件 |
| --- | --- |
| InvalidOperationException | パラメータ内のベース SRS は `null` です。パラメータ内の投影方法は `null` です。 |

### 関連項目

* class [ProjectedSpatialReferenceSystem](../../projectedspatialreferencesystem/)
* class [ProjectedSpatialReferenceSystemParameters](../../projectedspatialreferencesystemparameters/)
* class [Identifier](../../identifier/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


