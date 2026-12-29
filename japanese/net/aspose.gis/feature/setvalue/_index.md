---
title: "Feature.SetValue"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Feature メソッド。属性の新しい値を設定します。"
type: docs
weight: 100
url: /ja/net/aspose.gis/feature/setvalue/
---
## Feature.SetValue&lt;T&gt; method

属性に新しい値を設定します。

```csharp
public void SetValue<T>(string attributeName, T value)
```

| パラメーター | 説明 |
| --- | --- |
| T | 値の型。 |
| attributeName | 属性の名前です。 |
| 値 | 属性の値。 |

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | 属性名は`null`です。 |
| ArgumentException | このレイヤーには、この名前の属性は存在しません。 |
| InvalidOperationException | 属性はロックされていません。 |
| InvalidCastException | 値の型は IConvertible を実装していません。 |
| FormatException | 値の形式が正しくないため、変換に失敗しました。 |
| OverflowException | オーバーフローが原因で変換に失敗しました。 |

## 備考

このメソッドは値を属性の型に自動的に変換します。

### 関連項目

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


