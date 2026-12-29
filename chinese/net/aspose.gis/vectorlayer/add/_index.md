---
title: "VectorLayer.Add"
second_title: "Aspose.GIS for .NET API 参考"
description: "VectorLayer 方法。如果 VectorLayers 的 Driver 支持，则向图层添加新要素。"
type: docs
weight: 80
url: /zh/net/aspose.gis/vectorlayer/add/
---
## Add(Feature) {#add}

如果由 [`VectorLayer`](../) 的 [`Driver`](../driver/) 支持，则向图层添加新要素。

```csharp
public virtual void Add(Feature feature)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| feature | Feature | 要添加的要素。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| InvalidOperationException | 如果图层为只读，则抛出此异常。 |

### 另见

* class [Feature](../../feature/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Add(Feature, IFeatureStyle) {#add_1}

如果由 [`VectorLayer`](../) 的 [`Driver`](../driver/) 支持，则向图层添加具有指定样式的新要素。

```csharp
public virtual void Add(Feature feature, IFeatureStyle style)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| feature | Feature | 要添加的要素。 |
| style | IFeatureStyle | 要素样式。使用 `null` 表示缺少样式。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| InvalidOperationException | 如果图层不支持样式或为只读，则抛出此异常。 |
| InvalidOperationException | 如果可编辑图层不支持样式，则抛出此异常。 |
| ArgumentException | 如果样式与驱动程序类型不匹配，则会抛出此异常。 |

### 另见

* class [Feature](../../feature/)
* interface [IFeatureStyle](../../ifeaturestyle/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


