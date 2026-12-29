---
title: "クラス ProjectedSpatialReferenceSystemParameters"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Aspose.Gis.SpatialReferencing.ProjectedSpatialReferenceSystemParameters クラス。投影 SRS を作成するためのパラメーターです。いくつかのパラメーターにはデフォルトがあります。合理的なデフォルトが設定されているパラメーターもあるので、すべてを指定する必要はありません。これらのパラメーターに `null` を割り当てると、デフォルト値が使用されます。ProjectionMethodName と Base にはデフォルトがなく、これらのプロパティには非 null の値を割り当てる必要があります。"
type: docs
weight: 4680
url: /ja/net/aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/
---
## ProjectedSpatialReferenceSystemParameters class

投影 SRS を作成するためのパラメーターです。いくつかのパラメーターにはデフォルトがあります。合理的なデフォルトが設定されているパラメーターもあるので、すべてを指定する必要はありません。これらのパラメーターに `null` を割り当てると、デフォルト値が使用されます。[`ProjectionMethodName`](./projectionmethodname/) と [`Base`](./base/) にはデフォルトがなく、非 `null` の値を割り当てる必要があります。

```csharp
public class ProjectedSpatialReferenceSystemParameters
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [ProjectedSpatialReferenceSystemParameters](projectedspatialreferencesystemparameters/)() | 新しいインスタンスを作成します。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [AxisesOrder](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/axisesorder/) { get; set; } | 軸の順序です。デフォルトは XY です。 |
| [Base](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/base/) { get; set; } | 基底地理 SRS（投影が適用される SRS）。有効な SRS を作成するには、このプロパティを `null` でない値に設定する必要があります。このプロパティにはデフォルトがありません。 |
| [LinearUnit](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/linearunit/) { get; set; } | この SRS で使用される単位です。デフォルトは [`Meter`](../unit/meter/) です。 |
| [Name](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/name/) { get; set; } | 投影 SRS の名前です。デフォルトは "Unnamed" です。 |
| [ProjectionMethodIdentifier](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/projectionmethodidentifier/) { get; set; } | 投影方法の識別子です。デフォルト値はなく、投影に識別子を付与したい場合はこのパラメーターを `null` でない値に設定できます。そうした場合、識別子が一貫した投影方法名であることを保証するのは使用者の責任です（このプロパティを設定しても投影方法名は変更されません）。 |
| [ProjectionMethodName](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/projectionmethodname/) { get; set; } | 投影方法の名前です。デフォルトはなく、投影名のない投影 SRS は無意味なため、このパラメーターを `null` でない値に設定する必要があります。 |
| [XAxis](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/xaxis/) { get; set; } | X（水平）次元を表す軸です。デフォルトは東方向の軸です。 |
| [YAxis](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/yaxis/) { get; set; } | Y（垂直）次元を表す軸です。デフォルトは北方向の軸です。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| [AddProjectionParameter](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/addprojectionparameter/)(string, double) | この SRS に投影パラメーターを追加します。同名のパラメーターが既に追加されている場合は更新します。 |
| [GetProjectionParameter](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/getprojectionparameter/)(string) | 指定された名前の投影パラメーターを取得します。 |

### 関連項目

* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


