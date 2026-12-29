---
title: "TopoJsonOptions.DefaultObjectName"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "TopoJsonOptions プロパティ。デフォルトでフィーチャが配置されるオブジェクトの名前"
type: docs
weight: 20
url: /ja/net/aspose.gis.formats.topojson/topojsonoptions/defaultobjectname/
---
## TopoJsonOptions.DefaultObjectName property

デフォルトでフィーチャが配置されるオブジェクトの名前。

```csharp
public string DefaultObjectName { get; set; }
```

## 備考

これは書き込みオプションであり、読み取りには影響しません。TopoJSON には任意の数の名前付きオブジェクトを含めることができます。各オブジェクトは複数のフィーチャを含めることができます。フィーチャを配置するオブジェクトを指定するには、[`ObjectNameAttribute`](../objectnameattribute/) プロパティを使用します。[`ObjectNameAttribute`](../objectnameattribute/) という名前の属性が `null` であるか、あるフィーチャに対して設定されていない場合、そのフィーチャは `DefaultObjectName` という名前のオブジェクトに追加されます。[`ObjectNameAttribute`](../objectnameattribute/) という名前の属性が [`Attributes`](../../../aspose.gis/vectorlayer/attributes/) コレクションに存在しない場合、すべてのフィーチャは [`ObjectNameAttribute`](../objectnameattribute/) という名前のオブジェクトに配置されます。デフォルト値は "unnamed" です。

### 関連項目

* class [TopoJsonOptions](../)
* namespace [Aspose.Gis.Formats.TopoJson](../../topojsonoptions/)
* assembly [Aspose.GIS](../../../)


