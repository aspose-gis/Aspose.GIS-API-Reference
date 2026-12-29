---
title: "Feature.IsValueNull"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Feature メソッド。指定された属性が明示的に null 値に設定されているかどうかを判定します。"
type: docs
weight: 80
url: /ja/net/aspose.gis/feature/isvaluenull/
---
## Feature.IsValueNull method

指定された属性が明示的に `null` 値に設定されているかどうかを判断します。

```csharp
public bool IsValueNull(string attributeName)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| attributeName | String | 属性の名前。 |

### 戻り値

`true` は属性値が `null` の場合、そうでなければ `false`。

### 例外

| 例外 | 条件 |
| --- | --- |
| InvalidOperationException | 属性はロックされていません。 |
| ArgumentException | このレイヤーには、この名前の属性は存在しません。 |
| ArgumentNullException | 属性名は`null`です。 |

### 関連項目

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


