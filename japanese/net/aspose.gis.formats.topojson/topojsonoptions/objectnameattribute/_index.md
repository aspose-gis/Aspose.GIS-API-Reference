---
title: "TopoJsonOptions.ObjectNameAttribute"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "TopoJsonOptions プロパティ。フィーチャを含むオブジェクトの名前を反映する属性の名前"
type: docs
weight: 40
url: /ja/net/aspose.gis.formats.topojson/topojsonoptions/objectnameattribute/
---
## TopoJsonOptions.ObjectNameAttribute property

フィーチャを含むオブジェクトの名前を反映する属性の名前。

```csharp
public string ObjectNameAttribute { get; set; }
```

## 備考

TopoJSON には任意の数の名前付きオブジェクトを含めることができます。各オブジェクトは複数のフィーチャを含めることができます。名前付きオブジェクトの詳細については TopoJSON 仕様を参照してください。TopoJSON を読み取る際、このプロパティは、フィーチャを含むオブジェクトの名前を反映すべき属性を指定します。TopoJSON を書き込む際、このプロパティは、オブジェクト内でフィーチャをグループ化するために使用すべき属性を指定します。デフォルトは "topojson_object_name" です。

### 関連項目

* class [TopoJsonOptions](../)
* namespace [Aspose.Gis.Formats.TopoJson](../../topojsonoptions/)
* assembly [Aspose.GIS](../../../)


