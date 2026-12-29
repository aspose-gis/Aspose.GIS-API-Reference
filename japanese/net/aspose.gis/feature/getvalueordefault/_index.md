---
title: "Feature.GetValueOrDefault"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Feature メソッド。属性の値を取得し、値が未設定または null の場合は DefaultValue を返します"
type: docs
weight: 40
url: /ja/net/aspose.gis/feature/getvalueordefault/
---
## GetValueOrDefault&lt;T&gt;(string) {#getvalueordefault_1}

属性の値を取得し、未設定または `null` の場合は [`DefaultValue`](../../featureattribute/defaultvalue/) を返します。

```csharp
public T GetValueOrDefault<T>(string attributeName)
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

このメソッドは、ジェネリック型パラメータで要求された型に値を自動的に変換します。

### 関連項目

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)

---

## GetValueOrDefault(string, object) {#getvalueordefault}

属性の値を取得し、未設定または `null` の場合は [`DefaultValue`](../../featureattribute/defaultvalue/) を返します。

```csharp
public object GetValueOrDefault(string attributeName, object defaultValue = null)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| attributeName | String | 属性の名前。 |
| defaultValue | Object | 属性値が欠損している場合に返す値。デフォルト値は `null` です。 |

### 戻り値

属性の値。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | 属性名は`null`です。 |
| ArgumentException | このレイヤーには、この名前の属性は存在しません。 |
| InvalidOperationException | 属性はロックされていません。 |
| InvalidOperationException | この属性の値はこの機能に対して設定されていません。 |

### 関連項目

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)

---

## GetValueOrDefault&lt;T&gt;(string, object) {#getvalueordefault_2}

属性の値を取得し、未設定または `null` の場合は [`DefaultValue`](../../featureattribute/defaultvalue/) を返します。

```csharp
public T GetValueOrDefault<T>(string attributeName, object defaultValue)
```

| パラメーター | 説明 |
| --- | --- |
| T | 値の期待型。 |
| attributeName | 属性の名前。 |
| defaultValue | 属性値が欠損している場合に返す値。 |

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

このメソッドは、ジェネリック型パラメータで要求された型に値を自動的に変換します。

### 関連項目

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


