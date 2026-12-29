---
title: "Feature.GetValues"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Feature メソッド。すべての属性の値を配列で返します"
type: docs
weight: 50
url: /ja/net/aspose.gis/feature/getvalues/
---
## Feature.GetValues method

すべての属性の値を配列で返します。

```csharp
public int GetValues(object[] values, object defaultValue = null)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| 値 | Object[] | 属性値をコピーする先の配列です。 |
| defaultValue | Object | 属性値が存在しない（未設定）場合に返す値です。デフォルト値は `null` です。'unset' と '`null`' の値を区別するために 'DBNull.Value' の使用を検討してください。 |

### 戻り値

コピーされた属性の数です。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | 引数は `null` です。 |
| InvalidOperationException | 属性はロックされていません。 |

## 備考

フィーチャの値属性は、パラメータとして渡される values 配列にコピーされます。未設定の値を持つ属性については、指定された 'unsetValue' パラメータが返されます。values 配列の長さはフィーチャの属性数と一致する必要はありません。配列の長さが属性数より大きい場合、すべての属性値が配列にコピーされます。長さが短い場合は、配列の長さ分だけの属性値が、属性のインデックス 0 から始まる順序で配列にコピーされます。

### 関連項目

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


