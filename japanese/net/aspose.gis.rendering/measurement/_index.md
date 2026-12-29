---
title: "構造体 Measurement"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Aspose.Gis.Rendering.Measurement 構造体。レンダー測定を示す数値です。"
type: docs
weight: 4190
url: /ja/net/aspose.gis.rendering/measurement/
---
## Measurement structure

レンダリング測定を示す数値です。

```csharp
public struct Measurement
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [Measurement](measurement/)(double, Unit) | 新しいインスタンスを作成します。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| static [Zero](../../aspose.gis.rendering/measurement/zero/) { get; } | 長さがゼロの測定です。 |
| [Unit](../../aspose.gis.rendering/measurement/unit/) { get; } | 測定単位です。 |
| [Value](../../aspose.gis.rendering/measurement/value/) { get; } | 測定の長さを示す数値です。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| static [Inches](../../aspose.gis.rendering/measurement/inches/)(double) | インチ単位の長さを表す `Measurement` の新しいインスタンスを返します。 |
| static [MapUnits](../../aspose.gis.rendering/measurement/mapunits/)(double) | マップの空間参照単位での長さを表す `Measurement` の新しいインスタンスを返します。 |
| static [MetersOnEarth](../../aspose.gis.rendering/measurement/metersonearth/)(double) | 地球上のメートル単位の長さを表す `Measurement` の新しいインスタンスを返します。 |
| static [Millimeters](../../aspose.gis.rendering/measurement/millimeters/)(double) | ミリメートル単位の長さを表す `Measurement` の新しいインスタンスを返します。 |
| static [Pixels](../../aspose.gis.rendering/measurement/pixels/)(double) | ピクセル単位の長さを表す `Measurement` の新しいインスタンスを返します。 |
| static [Points](../../aspose.gis.rendering/measurement/points/)(double) | ポイント単位の長さを表す `Measurement` の新しいインスタンスを返します。 |
| override [ToString](../../aspose.gis.rendering/measurement/tostring/)() | このインスタンスを文字列に変換して返します。 |
| [operator /](../../aspose.gis.rendering/measurement/op_division/) | 測定値を係数で除算します。 |
| [implicit operator](../../aspose.gis.rendering/measurement/op_implicit/) | ピクセル単位の長さを表す `Measurement` の新しいインスタンスを返します。 |
| [operator *](../../aspose.gis.rendering/measurement/op_multiply/) | 測定値を係数で乗算します。 |

### 関連項目

* namespace [Aspose.Gis.Rendering](../../aspose.gis.rendering/)
* assembly [Aspose.GIS](../../)


