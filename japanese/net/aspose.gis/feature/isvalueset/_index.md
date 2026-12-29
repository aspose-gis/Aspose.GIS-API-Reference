---
title: "Feature.IsValueSet"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Feature メソッド。この feature に属性値が設定されているか確認します。"
type: docs
weight: 90
url: /ja/net/aspose.gis/feature/isvalueset/
---
## Feature.IsValueSet method

このフィーチャで属性値が設定されているか確認します。

```csharp
public bool IsValueSet(string attributeName)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| attributeName | String | 属性の名前。 |

### 戻り値

`true` は指定された属性の値が設定されている場合、そうでなければ `false`。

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


