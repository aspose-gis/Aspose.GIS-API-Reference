---
title: "クラス Projection"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Aspose.Gis.SpatialReferencing.Projection クラス。経度と緯度を x y に変換するパラメータを持つ投影法を表します。"
type: docs
weight: 4690
url: /ja/net/aspose.gis.spatialreferencing/projection/
---
## Projection class

パラメータ付きの投影法を表し、(longitude, latitude) を (x, y) に変換します。

```csharp
public class Projection : IdentifiableObject
```

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [AngularParametersUnit](../../aspose.gis.spatialreferencing/projection/angularparametersunit/) { get; } | 角度パラメータに使用される単位。 |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | このオブジェクトの識別子が EPSG 識別子の場合はそのコードを返します。それ以外の場合は -1 を返します。 |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | この識別可能オブジェクトの識別子。 |
| [LinearParametersUnit](../../aspose.gis.spatialreferencing/projection/linearparametersunit/) { get; } | 線形パラメータに使用される単位。 |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | このオブジェクトの名前。 |
| [ParametersNames](../../aspose.gis.spatialreferencing/projection/parametersnames/) { get; } | この投影に与えられたパラメータ名の列挙可能なコレクションを取得します。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| [GetParameterValue](../../aspose.gis.spatialreferencing/projection/getparametervalue/)(string, ParameterType) | この投影法の指定された名前のパラメータを取得します。 |
| [IsEquivalent](../../aspose.gis.spatialreferencing/projection/isequivalent/)(Projection) | 2つの投影法が等価かどうかを判定します。等価な投影法は (longitude, latitude) を (x, y) に同じ方法でマッピングします。 |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | 現在のオブジェクトを表す文字列を返します。 |
| [TryGetParameterValue](../../aspose.gis.spatialreferencing/projection/trygetparametervalue/)(string, ParameterType) | この投影法の指定された名前のパラメータを取得します。該当するパラメータがない場合は `null` を返します。 |

### 関連項目

* class [IdentifiableObject](../identifiableobject/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


