---
title: "Feature.GetValuesList"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Feature メソッド。属性シーケンスの値をリストとして取得します。"
type: docs
weight: 70
url: /ja/net/aspose.gis/feature/getvalueslist/
---
## Feature.GetValuesList&lt;T&gt; method

属性シーケンスの値をリストとして取得します。

```csharp
public List<T> GetValuesList<T>(string attributeName, string separator, int count = 0)
```

| パラメーター | 説明 |
| --- | --- |
| T | 値の期待される型。 |
| attributeName | 属性の名前。 |
| separator | 属性名とシーケンスのインデックス値を区切るために使用される文字列。 |
| count | 返す値の数（欠損した値は null で埋められます） |

### 戻り値

シーケンスインデックス値で名前が異なる属性の値のリスト。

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

これは [`GetValue`](../getvalue/) を使用して単一の値を取得します。そのため、このメソッドはジェネリック型パラメータで要求された型に自動的に値を変換します。インデックス 0 の属性が見つからない場合は ArgumentException が生成されます。

### 関連項目

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


