---
title: "类 LayeredSymbolizer"
second_title: "Aspose.GIS for .NET API 参考"
description: "Aspose.Gis.Rendering.Symbolizers.LayeredSymbolizer 类。一个渲染多个其他符号化器的符号化器"
type: docs
weight: 4280
url: /zh/net/aspose.gis.rendering.symbolizers/layeredsymbolizer/
---
## LayeredSymbolizer class

一个渲染多个其他符号器的符号器。

```csharp
public class LayeredSymbolizer : VectorSymbolizer, IReadOnlyList<VectorSymbolizer>
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [LayeredSymbolizer](layeredsymbolizer/#constructor)() | 创建新实例。 |
| [LayeredSymbolizer](layeredsymbolizer/#constructor_1)(RenderingOrder) | 创建新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Count](../../aspose.gis.rendering.symbolizers/layeredsymbolizer/count/) { get; } | 获取符号化器的数量。 |
| [Item](../../aspose.gis.rendering.symbolizers/layeredsymbolizer/item/) { get; } | 获取指定索引处的符号化器。 |
| [RenderingOrder](../../aspose.gis.rendering.symbolizers/layeredsymbolizer/renderingorder/) { get; set; } | 确定渲染顺序。ByFeatures - 为该要素渲染所有符号化器，然后继续下一个要素。ByLayers - 使用该符号化器渲染所有要素，然后继续下一个符号化器。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [Add](../../aspose.gis.rendering.symbolizers/layeredsymbolizer/add/)(VectorSymbolizer) | 添加指定的符号化器。 |
| [GetEnumerator](../../aspose.gis.rendering.symbolizers/layeredsymbolizer/getenumerator/)() | 返回一个遍历集合的枚举器。 |

### 另见

* class [VectorSymbolizer](../vectorsymbolizer/)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../aspose.gis.rendering.symbolizers/)
* assembly [Aspose.GIS](../../)


