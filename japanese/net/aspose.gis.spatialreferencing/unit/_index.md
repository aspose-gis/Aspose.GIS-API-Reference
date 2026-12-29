---
title: "クラス Unit"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Aspose.Gis.SpatialReferencing.Unit クラス。測定単位を表します"
type: docs
weight: 4740
url: /ja/net/aspose.gis.spatialreferencing/unit/
---
## Unit class

測定単位を表します。

```csharp
public class Unit : IdentifiableObject
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [Unit](unit/)(string, double, Identifier) | 新しいインスタンスを作成します。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| static [Degree](../../aspose.gis.spatialreferencing/unit/degree/) { get; } | 度を表す単位を取得します。 |
| static [Meter](../../aspose.gis.spatialreferencing/unit/meter/) { get; } | メートルを表す単位を取得します。 |
| static [Radian](../../aspose.gis.spatialreferencing/unit/radian/) { get; } | ラジアンを表す単位を取得します。 |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | このオブジェクトの識別子が EPSG 識別子の場合はそのコードを返します。それ以外の場合は -1 を返します。 |
| [Factor](../../aspose.gis.spatialreferencing/unit/factor/) { get; } | 長さ単位の場合はメートルへの係数、角度単位の場合はラジアンへの係数です。 |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | この識別可能オブジェクトの識別子。 |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | このオブジェクトの名前。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| [Apply](../../aspose.gis.spatialreferencing/unit/apply/)(double) | このインスタンスで記述された単位に引数を変換します。 |
| [Deapply](../../aspose.gis.spatialreferencing/unit/deapply/)(double) | このインスタンスで記述された単位からラジアンまたはメートルに引数を変換します。 |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | 現在のオブジェクトを表す文字列を返します。 |

### 関連項目

* class [IdentifiableObject](../identifiableobject/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


