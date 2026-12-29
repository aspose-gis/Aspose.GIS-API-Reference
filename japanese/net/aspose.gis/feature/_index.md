---
title: "クラス Feature"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Aspose.Gis.Feature クラス。ジオメトリとユーザー定義属性で構成される地理的フィーチャ。"
type: docs
weight: 1620
url: /ja/net/aspose.gis/feature/
---
## Feature class

ジオメトリとユーザー定義属性で構成される地理的フィーチャ。

```csharp
public class Feature
```

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [Geometry](../../aspose.gis/feature/geometry/) { get; set; } | フィーチャのジオメトリを取得または設定します。`null` にできません。欠損ジオメトリを示すには [`Null`](../../aspose.gis.geometries/geometry/null/) を使用してください。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| [CopyValues](../../aspose.gis/feature/copyvalues/)(Feature) | 別のフィーチャから属性の値をコピーします。 |
| [GetValue](../../aspose.gis/feature/getvalue/#getvalue)(string) | 属性の値を取得します。 |
| [GetValue&lt;T&gt;](../../aspose.gis/feature/getvalue/#getvalue_1)(string) | 属性の値を取得します。 |
| [GetValueOrDefault](../../aspose.gis/feature/getvalueordefault/#getvalueordefault)(string, object) | 属性の値を取得します。値が設定されていないまたは `null` の場合は [`DefaultValue`](../featureattribute/defaultvalue/) を使用します。 |
| [GetValueOrDefault&lt;T&gt;](../../aspose.gis/feature/getvalueordefault/#getvalueordefault_1)(string) | 属性の値を取得します。値が設定されていないまたは `null` の場合は [`DefaultValue`](../featureattribute/defaultvalue/) を使用します。 |
| [GetValueOrDefault&lt;T&gt;](../../aspose.gis/feature/getvalueordefault/#getvalueordefault_2)(string, object) | 属性の値を取得します。値が設定されていないまたは `null` の場合は [`DefaultValue`](../featureattribute/defaultvalue/) を使用します。 |
| [GetValues](../../aspose.gis/feature/getvalues/)(object[], object) | すべての属性の値を配列で返します。 |
| [GetValuesDump](../../aspose.gis/feature/getvaluesdump/)(object) | すべての属性の値を配列で返します。追加のメモリ割り当てを避けるために [`GetValues`](./getvalues/) メソッドの使用を検討してください。 |
| [GetValuesList&lt;T&gt;](../../aspose.gis/feature/getvalueslist/)(string, string, int) | 属性シーケンスの値をリストとして取得します。 |
| [IsValueNull](../../aspose.gis/feature/isvaluenull/)(string) | 指定された属性が明示的に `null` 値に設定されているかどうかを判断します。 |
| [IsValueSet](../../aspose.gis/feature/isvalueset/)(string) | このフィーチャで属性値が設定されているか確認します。 |
| [SetValue&lt;T&gt;](../../aspose.gis/feature/setvalue/)(string, T) | 属性に新しい値を設定します。 |
| [SetValueNull](../../aspose.gis/feature/setvaluenull/)(string) | 属性の値を `null` に設定します。 |
| [SetValues](../../aspose.gis/feature/setvalues/)(object[]) | すべての属性に新しい値を設定します。また、1 回の呼び出しで値設定を簡素化するために [`CopyValues`](./copyvalues/) メソッドの使用も検討してください。 |
| [UnsetValue](../../aspose.gis/feature/unsetvalue/)(string) | このフィーチャから属性値を削除します。 |

### 関連項目

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


