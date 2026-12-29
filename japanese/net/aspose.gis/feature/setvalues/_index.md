---
title: "Feature.SetValues"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Feature メソッド。すべての属性に新しい値を設定します。また、1 回の呼び出しで値設定を簡略化するために CopyValues メソッドの使用も検討してください"
type: docs
weight: 120
url: /ja/net/aspose.gis/feature/setvalues/
---
## Feature.SetValues method

すべての属性に新しい値を設定します。また、1 回の呼び出しで値設定を簡略化するために [`CopyValues`](../copyvalues/) メソッドの使用も検討してください。

```csharp
public int SetValues(object[] values)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| 値 | Object[] | 新しい値の配列。 |

### 戻り値

設定された属性値の数。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | 引数は `null` にできません。 |
| ArgumentException | このレイヤーには、この名前の属性は存在しません。 |
| InvalidOperationException | 属性はロックされていません。 |
| InvalidCastException | 値の型は IConvertible を実装していません。 |
| FormatException | 値の形式が正しくないため、変換に失敗しました。 |
| OverflowException | オーバーフローが原因で変換に失敗しました。 |

## 備考

このメソッドは各値を属性の型に自動的に変換します。values 配列の長さはフィーチャの属性数と一致する必要はありません。配列の長さが属性数より大きい場合、すべての配列値が属性にコピーされます。短い場合は、配列長分の値だけが属性にコピーされ、属性インデックス 0 から始まります。

### 関連項目

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


