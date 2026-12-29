---
title: "FeatureAttribute.DefaultValue"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "FeatureAttribute プロパティ。欠損データを示す属性の値を取得または設定します"
type: docs
weight: 50
url: /ja/net/aspose.gis/featureattribute/defaultvalue/
---
## FeatureAttribute.DefaultValue property

欠損データを示す属性の値を取得または設定します。

```csharp
public object DefaultValue { get; set; }
```

### 例外

| 例外 | 条件 |
| --- | --- |
| InvalidOperationException | 属性はロックされています。 |
| InvalidOperationException | この属性は `null` 値を許可しません。 |

## 備考

属性が `null` 値を許可しない場合に、欠損情報を表す値です。`null` 値を許可する属性については（[`CanBeNull`](../canbenull/) == `true`）、`DefaultValue` は明示的に変更しない限り `null` です。

### 関連項目

* class [FeatureAttribute](../)
* namespace [Aspose.Gis](../../featureattribute/)
* assembly [Aspose.GIS](../../../)


