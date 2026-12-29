---
title: "Feature.CopyValues"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Feature メソッド。他の feature から属性の値をコピーします"
type: docs
weight: 20
url: /ja/net/aspose.gis/feature/copyvalues/
---
## Feature.CopyValues method

別のフィーチャから属性の値をコピーします。

```csharp
public void CopyValues(Feature inputFeature)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| inputFeature | Feature | コピー元となる feature。 |

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | 引数は `null` です。 |
| ArgumentException | このレイヤーには、この名前の属性は存在しません。 |
| InvalidOperationException | 属性はロックされていません。 |
| InvalidOperationException | 入力値が null であり、この feature の属性は null にできません。 |
| [GisException](../../gisexception/) | 属性は同じ名前ですが、feature 間でデータ型が異なります。 |

## 備考

このメソッドは一致する名前の属性のみをコピーします。

### 関連項目

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


