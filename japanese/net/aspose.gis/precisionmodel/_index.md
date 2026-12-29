---
title: "クラス PrecisionModel"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Aspose.Gis.PrecisionModel クラス。PrecisionModel は座標の有効桁数を指定します。"
type: docs
weight: 3700
url: /ja/net/aspose.gis/precisionmodel/
---
## PrecisionModel class

`PrecisionModel` は座標の有効桁数を指定します。

```csharp
public abstract class PrecisionModel : IEquatable<PrecisionModel>
```

## プロパティ

| 名前 | 説明 |
| --- | --- |
| static [Exact](../../aspose.gis/precisionmodel/exact/) { get; } | 正確な精度モデルを返します。正確な精度モデルでは、double 値のすべての桁が有効です。 |
| [IsExact](../../aspose.gis/precisionmodel/isexact/) { get; } | この精度モデルが正確かどうかを示す値を取得します。 |
| [IsRounding](../../aspose.gis/precisionmodel/isrounding/) { get; } | この精度モデルが丸めかどうかを示す値を取得します。 |
| abstract [SignificantDigits](../../aspose.gis/precisionmodel/significantdigits/) { get; } | 丸め精度モデルの場合、有効桁数を取得します。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| static [Rounding](../../aspose.gis/precisionmodel/rounding/)(int) | 丸め精度モデルを返します。丸め精度モデルでは、限られた桁数だけが有効です。 |
| override [Equals](../../aspose.gis/precisionmodel/equals/#equals_1)(object) | 現在のオブジェクトが同じ型の別のオブジェクトと等しいかどうかを示します。 |
| [Equals](../../aspose.gis/precisionmodel/equals/#equals)(PrecisionModel) | 現在のオブジェクトが同じ型の別のオブジェクトと等しいかどうかを示します。 |
| override [GetHashCode](../../aspose.gis/precisionmodel/gethashcode/)() | デフォルトのハッシュ関数として機能します。 |
| [operator ==](../../aspose.gis/precisionmodel/op_equality/) | 演算子 == を実装します。 |
| [operator !=](../../aspose.gis/precisionmodel/op_inequality/) | 演算子 != を実装します。 |

## 備考

PrecisionModel には 2 つのタイプがあります：Exact `PrecisionModel`（すべての桁が有効）；Rounded `PrecisionModel`（一部の桁が有効）。`PrecisionModel` は [`VectorLayer`](../vectorlayer/) に対して [`DriverOptions`](../driveroptions/) を介して設定でき、ジオメトリの書き込みまたは読み取り時に座標を丸めます。

### 関連項目

* property [XYPrecisionModel](../driveroptions/xyprecisionmodel/)
* property [ZPrecisionModel](../driveroptions/zprecisionmodel/)
* property [MPrecisionModel](../driveroptions/mprecisionmodel/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


