---
title: "クラス FeatureAttributeCollection"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Aspose.Gis.FeatureAttributeCollection クラス。FeatureAttributeCollection は Feature に利用可能な属性を定義します。"
type: docs
weight: 1640
url: /ja/net/aspose.gis/featureattributecollection/
---
## FeatureAttributeCollection class

`FeatureAttributeCollection` は、[`Feature`](../feature/) に利用可能な属性を定義します。

```csharp
public sealed class FeatureAttributeCollection : IEnumerable<FeatureAttribute>
```

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [Count](../../aspose.gis/featureattributecollection/count/) { get; } | [`Feature`](../feature/) の属性数を取得します。 |
| [IsLocked](../../aspose.gis/featureattributecollection/islocked/) { get; } | この属性コレクションがロックされているかどうかを示す値を取得します。 |
| [Item](../../aspose.gis/featureattributecollection/item/) { get; set; } | 指定されたインデックスの [`FeatureAttribute`](../featureattribute/) を取得または設定します。 |
| [Item](../../aspose.gis/featureattributecollection/item/) { get; } | 指定された名前で [`FeatureAttribute`](../featureattribute/) を取得または設定します。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| [Add](../../aspose.gis/featureattributecollection/add/)(FeatureAttribute) | 属性をコレクションに追加します。 |
| [Contains](../../aspose.gis/featureattributecollection/contains/)(string) | 属性コレクションに指定された名前の属性が含まれているかどうかを判断します。 |
| [GetEnumerator](../../aspose.gis/featureattributecollection/getenumerator/)() | コレクションを反復処理する列挙子を返します。 |
| [IndexOf](../../aspose.gis/featureattributecollection/indexof/)(string) | 属性を検索し、そのゼロベースインデックスを返します。 |
| [Lock](../../aspose.gis/featureattributecollection/lock/)() | この属性コレクションをロックして、さらなる変更を防止します。 |
| [Remove](../../aspose.gis/featureattributecollection/remove/#remove)(int) | 属性をコレクションから削除します。 |
| [Remove](../../aspose.gis/featureattributecollection/remove/#remove_1)(string) | 属性をコレクションから削除します。 |

### 関連項目

* class [FeatureAttribute](../featureattribute/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


