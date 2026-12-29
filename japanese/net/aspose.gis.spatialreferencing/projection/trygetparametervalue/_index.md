---
title: "Projection.TryGetParameterValue"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Projection メソッド。 この投影の指定された名前のパラメータを取得します。該当するパラメータがない場合は null を返します"
type: docs
weight: 60
url: /ja/net/aspose.gis.spatialreferencing/projection/trygetparametervalue/
---
## Projection.TryGetParameterValue method

この投影法の指定された名前のパラメータを取得します。該当するパラメータがない場合は `null` を返します。

```csharp
public double? TryGetParameterValue(string name, ParameterType type = ParameterType.Other)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| 名前 | String | パラメータの名前。 |
| type | ParameterType | パラメータの型。 単位係数を定義し、適用が解除されます：タイプが Linear の場合、[`LinearParametersUnit`](../linearparametersunit/) が適用解除され、結果はメートルになります。タイプが Angular の場合、[`AngularParametersUnit`](../angularparametersunit/) が適用解除され、結果はラジアンになります。タイプが Other の場合、パラメータ値はそのまま返されます。 |

### 戻り値

指定された名前のパラメータ、存在しない場合は `null`

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | 引数が null です。 |

### 関連項目

* enum [ParameterType](../../parametertype/)
* class [Projection](../)
* namespace [Aspose.Gis.SpatialReferencing](../../projection/)
* assembly [Aspose.GIS](../../../)


