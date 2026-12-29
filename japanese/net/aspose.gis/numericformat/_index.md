---
title: "NumericFormat クラス"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Aspose.Gis.NumericFormat クラス。NumericFormat はテキスト内の一般的な数値型をフォーマットするために使用されます"
type: docs
weight: 3440
url: /ja/net/aspose.gis/numericformat/
---
## NumericFormat class

`NumericFormat` はテキスト内の一般的な数値型をフォーマットするために使用されます。

```csharp
public abstract class NumericFormat
```

## プロパティ

| 名前 | 説明 |
| --- | --- |
| static [RoundTrip](../../aspose.gis/numericformat/roundtrip/) { get; } | 数値を文字列に変換した後、同じ数値に再解析できるように変換し、保証しようとします。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| static [Flat](../../aspose.gis/numericformat/flat/)(int) | 数値を指数表記なしの固定小数点テキストに変換します。 |
| static [General](../../aspose.gis/numericformat/general/)(int) | 数値の種類と精度指定子の有無に応じて、固定小数点表記または指数表記のいずれか、よりコンパクトな形式に変換します。使用が推奨されます。 |

## 備考

`NumericFormat` には 3 つのタイプがあります：General - 固定小数点または指数表記。桁数の一部が有効です。RoundTrip - 固定小数点または指数表記。最大桁数が有効です。Flat - 固定小数点表記。桁数の一部が有効です。`NumericFormat` は、ジオメトリを Well-Known Text (WKT) 表現に変換する際に数値形式を指定するため、[`IGeometry`](../../aspose.gis.geometries/igeometry/) に対して[`AsText`](../../aspose.gis.geometries/igeometry/astext/) を介して設定できます。

### 関連項目

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


