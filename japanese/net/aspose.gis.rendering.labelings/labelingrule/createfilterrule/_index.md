---
title: "LabelingRule.CreateFilterRule"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "LabelingRule メソッド。フィルタを通過したフィーチャにラベリングを適用する新しいルールを作成します。"
type: docs
weight: 20
url: /ja/net/aspose.gis.rendering.labelings/labelingrule/createfilterrule/
---
## LabelingRule.CreateFilterRule method

フィーチャがフィルターを通過したときにラベリングを適用する新しいルールを作成します。

```csharp
public static LabelingRule CreateFilterRule(Func<Feature, bool> filter, Labeling labeling)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| フィルタ | Func`2 | ラベリングを使用すべきタイミングを判定します。 |
| ラベリング | ラベリング | 適用するラベリング。 |

### 戻り値

新しい LabelingRule オブジェクト。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | フィルタは `null` です。 |

### 関連項目

* class [Feature](../../../aspose.gis/feature/)
* class [Labeling](../../labeling/)
* class [LabelingRule](../)
* namespace [Aspose.Gis.Rendering.Labelings](../../labelingrule/)
* assembly [Aspose.GIS](../../../)


