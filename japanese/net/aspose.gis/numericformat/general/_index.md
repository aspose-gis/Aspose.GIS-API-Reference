---
title: "NumericFormat.General"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "NumericFormat メソッド。数値の種類と精度指定子の有無に応じて、固定小数点表記または指数表記のいずれか、よりコンパクトな形式に変換します。使用が推奨されます。"
type: docs
weight: 30
url: /ja/net/aspose.gis/numericformat/general/
---
## NumericFormat.General method

数値の種類と精度指定子の有無に応じて、固定小数点表記または指数表記のいずれか、よりコンパクトな形式に変換します。使用が推奨されます。

```csharp
public static NumericFormat General(int precision = 0)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| precision | Int32 | 精度は結果文字列に現れる有効数字の最大数を定義します。精度が 0 の場合は値 "15" が使用されます。利用可能な最大精度は "17" です。 |

### 戻り値

一般フォーマット指定子です。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentOutOfRangeException | 有効数字の数が 0 未満または 17 を超えています。 |

## 備考

内部ではコードが WKT 用の数値文字列を次の方法で生成しています: coordinate.ToString("G", CultureInfo.InvariantCulture)。

### 関連項目

* class [NumericFormat](../)
* namespace [Aspose.Gis](../../numericformat/)
* assembly [Aspose.GIS](../../../)


