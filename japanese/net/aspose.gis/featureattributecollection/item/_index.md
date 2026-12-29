---
title: "FeatureAttributeCollection.Item"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "FeatureAttributeCollection プロパティ。指定されたインデックスの FeatureAttribute を取得または設定します"
type: docs
weight: 30
url: /ja/net/aspose.gis/featureattributecollection/item/
---
## FeatureAttributeCollection indexer (1 of 2)

指定されたインデックスの[`FeatureAttribute`](../../featureattribute/)を取得または設定します。

```csharp
public FeatureAttribute this[int index] { get; set; }
```

| パラメーター | 説明 |
| --- | --- |
| インデックス | 取得または設定する属性のゼロベースインデックスです。 |

### 戻り値

指定されたインデックスの属性です。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentOutOfRangeException | インデックスが範囲外です。 |
| InvalidOperationException | ロックされたコレクションを変更しようとしました。 |

### 関連項目

* class [FeatureAttribute](../../featureattribute/)
* class [FeatureAttributeCollection](../)
* namespace [Aspose.Gis](../../featureattributecollection/)
* assembly [Aspose.GIS](../../../)

---

## FeatureAttributeCollection indexer (2 of 2)

指定された名前の[`FeatureAttribute`](../../featureattribute/)を取得または設定します。

```csharp
public FeatureAttribute this[string name] { get; }
```

| パラメーター | 説明 |
| --- | --- |
| 名前 | 属性の名前です。 |

### 戻り値

指定された名前の属性、または見つからない場合は`null`です。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | 属性名は`null`です。 |

### 関連項目

* class [FeatureAttribute](../../featureattribute/)
* class [FeatureAttributeCollection](../)
* namespace [Aspose.Gis](../../featureattributecollection/)
* assembly [Aspose.GIS](../../../)


