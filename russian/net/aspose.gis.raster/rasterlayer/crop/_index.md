---
title: "RasterLayer.Crop"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод RasterLayer. Обрезает слой растра, используя форму фигуры и маску полосы."
type: docs
weight: 110
url: /ru/net/aspose.gis.raster/rasterlayer/crop/
---
## Crop(IGeometry, double[]) {#crop}

Обрезает растровый слой, используя форму (и маску канала).

```csharp
public RasterLayer Crop(IGeometry geometry, double[] masks = null)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| геометрия | IGeometry | Геометрия, представляющая форму фигуры. |
| маски | Double[] | Маска для обрезаемого слоя |

### Возвращаемое значение

Обрезанный растровый слой. Если пересечения не найдены, возвращает `null`.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Аргумент не может быть null. Имя параметра: geometry. |
| NotSupportedException | Аргумент не может отличаться от полигонa или поверхности. Имя параметра: geometry. |
| InvalidOperationException | Исходный слой не может быть другим CropRasterLayer. |
| [GisException](../../../aspose.gis/gisexception/) | Ошибка при обрезке слоя. |

### См. также

* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [RasterLayer](../)
* namespace [Aspose.Gis.Raster](../../rasterlayer/)
* assembly [Aspose.GIS](../../../)

---

## Crop(double[]) {#crop_1}

Обрезает растровый слой, используя маску канала).

```csharp
public RasterLayer Crop(double[] masks)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| маски | Double[] | Маска для обрезаемого слоя |

### Возвращаемое значение

Обрезанный растровый слой. Если пересечения не найдены, возвращает `null`.

### Исключения

| исключение | условие |
| --- | --- |
| InvalidOperationException |  |

### См. также

* class [RasterLayer](../)
* namespace [Aspose.Gis.Raster](../../rasterlayer/)
* assembly [Aspose.GIS](../../../)


