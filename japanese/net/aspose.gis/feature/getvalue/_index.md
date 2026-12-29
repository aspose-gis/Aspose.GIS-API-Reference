---
title: "Feature.GetValue"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Feature メソッド。属性の値を取得します"
type: docs
weight: 30
url: /ja/net/aspose.gis/feature/getvalue/
---
## GetValue(string) {#getvalue}

属性の値を取得します。

```csharp
public object GetValue(string attributeName)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| attributeName | String | 属性の名前。 |

### 戻り値

属性の値。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | 属性名は`null`です。 |
| ArgumentException | このレイヤーには、この名前の属性は存在しません。 |
| InvalidOperationException | 属性はロックされていません。 |
| InvalidOperationException | この属性の値はこの機能に対して設定されていません。 |

## 備考

レイヤーがその属性すべてに値を持つことを必須としない場合、このメソッドは欠落した値が要求されたときに InvalidOperationException がスローされる可能性があります。そのようなレイヤーを扱う場合は、[`GetValueOrDefault`](../getvalueordefault/) の使用を検討してください。

### 関連項目

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)

---

## GetValue&lt;T&gt;(string) {#getvalue_1}

属性の値を取得します。

```csharp
public T GetValue<T>(string attributeName)
```

| パラメーター | 説明 |
| --- | --- |
| T | 値の期待型。 |
| attributeName | 属性の名前。 |

### 戻り値

属性の値。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | 属性名は`null`です。 |
| ArgumentException | このレイヤーには、この名前の属性は存在しません。 |
| InvalidOperationException | 属性はロックされていません。 |
| InvalidOperationException | この属性の値はこの機能に対して設定されていません。 |
| InvalidCastException | 要求された型は IConvertible を実装していません。 |
| InvalidCastException | 属性の値は `null` ですが、要求された型は値型です。 |
| FormatException | 値の形式が正しくないため、変換に失敗しました。 |
| OverflowException | オーバーフローが原因で変換に失敗しました。 |

## 備考

このメソッドは、ジェネリック型パラメーターで要求された型に値を自動的に変換します。レイヤーがその属性すべてに値を持つことを必須としない場合、このメソッドは欠落した値が要求されたときに InvalidOperationException がスローされる可能性があります。そのようなレイヤーを扱う場合は、[`GetValueOrDefault`](../getvalueordefault/) の使用を検討してください。

### 関連項目

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


