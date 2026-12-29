---
title: "NumericFormat.Flat"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "NumericFormat メソッド。数値を指数表記なしの固定小数点テキストに変換します。"
type: docs
weight: 20
url: /ja/net/aspose.gis/numericformat/flat/
---
## NumericFormat.Flat method

数値を指数表記なしの固定小数点テキストに変換します。

```csharp
public static NumericFormat Flat(int significantDigits)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| significantDigits | Int32 | 有効数字の数。利用可能な最大精度は "308" です。 |

### 戻り値

丸め精度指定子です。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentOutOfRangeException | 有効数字の数が0未満または308を超えています。 |

## 備考

内部的にコードは WKT 用の数値文字列を次のように生成しています: coordinate.ToString(\"0.##..\", CultureInfo.InvariantCulture) の決定。

### 関連項目

* class [NumericFormat](../)
* namespace [Aspose.Gis](../../numericformat/)
* assembly [Aspose.GIS](../../../)


