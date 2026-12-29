---
title: "Feature.GetValuesDump"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Feature メソッド。すべての属性の値を配列で返します。追加のメモリ割り当てを避けるために GetValues メソッドの使用を検討してください。"
type: docs
weight: 60
url: /ja/net/aspose.gis/feature/getvaluesdump/
---
## Feature.GetValuesDump method

すべての属性の値を配列で返します。追加のメモリ割り当てを避けるために [`GetValues`](../getvalues/) メソッドの使用を検討してください。

```csharp
public object[] GetValuesDump(object defaultValue = null)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| defaultValue | Object | 属性値が存在しない（未設定）場合に返す値です。デフォルト値は `null` です。'unset' と '`null`' の値を区別するために 'DBNull.Value' の使用を検討してください。 |

### 戻り値

属性値をコピーするための新しい配列。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | 引数は `null` です。 |
| InvalidOperationException | 属性はロックされていません。 |

## 備考

機能の値属性は、パラメータとして渡される values 配列にコピーされます。値が設定されていない属性については、指定された 'unsetValue' パラメータが返されます。

### 関連項目

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


