---
title: "PrecisionModel.Rounding"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "PrecisionModel メソッド。丸め精度モデルを返します。丸め精度モデルでは、限られた桁数のみが有効です"
type: docs
weight: 20
url: /ja/net/aspose.gis/precisionmodel/rounding/
---
## PrecisionModel.Rounding method

丸め精度モデルを返します。丸め精度モデルでは、限られた桁数だけが有効です。

```csharp
public static PrecisionModel Rounding(int significantDigits)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| significantDigits | Int32 | 有効桁数。 |

### 戻り値

丸め精度モデル。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentOutOfRangeException | 有効桁数が 0 未満または 15 を超える場合です。 |

## 備考

座標に適用される場合、精度を下げるために次のコードが使用されます：

```csharp
double rounded = Math.Round(value, significantDigits);
```

### 関連項目

* class [PrecisionModel](../)
* namespace [Aspose.Gis](../../precisionmodel/)
* assembly [Aspose.GIS](../../../)


