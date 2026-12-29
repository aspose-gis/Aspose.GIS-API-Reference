---
title: "ShapefileDriver.CreateLayer"
second_title: "Aspose.GIS for .NET API 参考"
description: "ShapefileDriver method. 创建一个图层并打开以添加新要素"
type: docs
weight: 40
url: /zh/net/aspose.gis.formats.shapefile/shapefiledriver/createlayer/
---
## CreateLayer(string, ShapefileOptions) {#createlayer_9}

创建图层并以添加新要素的方式打开它。

```csharp
public VectorLayer CreateLayer(string path, ShapefileOptions options)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 路径 | 字符串 | 文件的路径。 |
| 选项 | ShapefileOptions | 特定于驱动程序的选项。 |

### 返回值

一个实例 [`VectorLayer`](../../../aspose.gis/vectorlayer/)。

### 异常

| 异常 | 条件 |
| --- | --- |
| InvalidOperationException | 该图层已存在。 |

### 另见

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [ShapefileOptions](../../shapefileoptions/)
* class [ShapefileDriver](../)
* namespace [Aspose.Gis.Formats.Shapefile](../../shapefiledriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, ShapefileOptions) {#createlayer_3}

创建图层并以添加新要素的方式打开它。

```csharp
public VectorLayer CreateLayer(AbstractPath path, ShapefileOptions options)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 路径 | AbstractPath | 文件的路径。 |
| 选项 | ShapefileOptions | 特定于驱动程序的选项。 |

### 返回值

一个实例 [`VectorLayer`](../../../aspose.gis/vectorlayer/)。

### 异常

| 异常 | 条件 |
| --- | --- |
| InvalidOperationException | 该图层已存在。 |

### 另见

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [ShapefileOptions](../../shapefileoptions/)
* class [ShapefileDriver](../)
* namespace [Aspose.Gis.Formats.Shapefile](../../shapefiledriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, DriverOptions, SpatialReferenceSystem) {#createlayer_2}

创建图层并以添加新要素的方式打开它。

```csharp
public override VectorLayer CreateLayer(AbstractPath path, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 路径 | AbstractPath | 文件的路径。 |
| 选项 | DriverOptions | 特定于驱动程序的选项。 |
| spatialReferenceSystem | SpatialReferenceSystem | 空间参考系统。 |

### 返回值

一个实例 [`VectorLayer`](../../../aspose.gis/vectorlayer/)。

### 异常

| 异常 | 条件 |
| --- | --- |
| InvalidOperationException | 该图层已存在。 |

### 另见

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [DriverOptions](../../../aspose.gis/driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [ShapefileDriver](../)
* namespace [Aspose.Gis.Formats.Shapefile](../../shapefiledriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, ShapefileOptions, SpatialReferenceSystem) {#createlayer_4}

创建图层并以添加新要素的方式打开它。

```csharp
public VectorLayer CreateLayer(AbstractPath path, ShapefileOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 路径 | AbstractPath | 文件的路径。 |
| 选项 | ShapefileOptions | 特定于驱动程序的选项。 |
| spatialReferenceSystem | SpatialReferenceSystem | 空间参考系统。 |

### 返回值

一个实例 [`VectorLayer`](../../../aspose.gis/vectorlayer/)。

### 异常

| 异常 | 条件 |
| --- | --- |
| InvalidOperationException | 该图层已存在。 |
| NotSupportedException | 驱动程序不支持空间参考系统。 |

### 另见

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [ShapefileOptions](../../shapefileoptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [ShapefileDriver](../)
* namespace [Aspose.Gis.Formats.Shapefile](../../shapefiledriver/)
* assembly [Aspose.GIS](../../../)


