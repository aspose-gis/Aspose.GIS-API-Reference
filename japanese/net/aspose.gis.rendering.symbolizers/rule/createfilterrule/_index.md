---
title: "Rule.CreateFilterRule"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Rule メソッド。フィルタを通過した場合にシンボライザーをフィーチャに適用する新しいルールを作成します。"
type: docs
weight: 20
url: /ja/net/aspose.gis.rendering.symbolizers/rule/createfilterrule/
---
## Rule.CreateFilterRule method

フィルターを通過したときにシンボライザーをフィーチャに適用する新しいルールを作成します。

```csharp
public static Rule CreateFilterRule(Func<Feature, bool> filter, VectorSymbolizer symbolizer)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| フィルタ | Func`2 | シンボライザーを使用すべきタイミングを決定します。 |
| symbolizer | VectorSymbolizer | 適用するシンボライザー。 |

### 戻り値

新しい Rule オブジェクトです。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | フィルタは `null` です。 |

### 関連項目

* class [Feature](../../../aspose.gis/feature/)
* class [VectorSymbolizer](../../vectorsymbolizer/)
* class [Rule](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../rule/)
* assembly [Aspose.GIS](../../../)


