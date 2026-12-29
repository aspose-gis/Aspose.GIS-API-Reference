---
title: "ProjectedSpatialReferenceSystemParameters.AddProjectionParameter"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "ProjectedSpatialReferenceSystemParameters メソッド。この SRS に投影パラメータを追加します。同名のパラメータが既に追加されている場合は更新します。"
type: docs
weight: 100
url: /ja/net/aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/addprojectionparameter/
---
## ProjectedSpatialReferenceSystemParameters.AddProjectionParameter method

この SRS に投影パラメーターを追加します。同名のパラメーターが既に追加されている場合は更新します。

```csharp
public void AddProjectionParameter(string parameterName, double value)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| parameterName | String | 投影パラメータの名前。 |
| value | Double | パラメータの値。値の単位は [`LinearUnit`](../linearunit/) または [`AngularUnit`](../../geographicspatialreferencesystem/angularunit/) の [`Base`](../base/) である必要があります。 |

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | *parameterName* は null です。 |

### 関連項目

* class [ProjectedSpatialReferenceSystemParameters](../)
* namespace [Aspose.Gis.SpatialReferencing](../../projectedspatialreferencesystemparameters/)
* assembly [Aspose.GIS](../../../)


