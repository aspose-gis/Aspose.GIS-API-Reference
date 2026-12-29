---
title: "FeaturesSequence.WhereLinq"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "FeaturesSequence メソッド。LINQ を使用して選択基準を単一のクエリに結合します。"
type: docs
weight: 110
url: /ja/net/aspose.gis/featuressequence/wherelinq/
---
## FeaturesSequence.WhereLinq method

linq を使用して選択基準を単一のクエリに結合します。

```csharp
public virtual FeaturesSequence WhereLinq(Func<Feature, bool> filteringPredicate)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| filteringPredicate | Func`2 | フィルタリング用のラムダ関数。 |

### 戻り値

選択条件を満たす属性値を持つフィーチャ。

### 例外

| 例外 | 条件 |
| --- | --- |
| NullReferenceException | ベースシーケンスが null であるか、述語が null の場合。 |

### 関連項目

* class [Feature](../../feature/)
* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)


