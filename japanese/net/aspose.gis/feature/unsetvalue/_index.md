---
title: "Feature.UnsetValue"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Feature メソッド。この feature から属性値を削除します。"
type: docs
weight: 130
url: /ja/net/aspose.gis/feature/unsetvalue/
---
## Feature.UnsetValue method

このフィーチャから属性値を削除します。

```csharp
public void UnsetValue(string attributeName)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| attributeName | String | 属性の名前。 |

### 例外

| 例外 | 条件 |
| --- | --- |
| InvalidOperationException | 属性はロックされていません。 |
| InvalidOperationException | この属性の値は解除できません。 |
| ArgumentException | このレイヤーには、この名前の属性は存在しません。 |
| ArgumentNullException | 属性名は`null`です。 |

### 関連項目

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


