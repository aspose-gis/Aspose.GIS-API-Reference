---
title: "Surface.ToLinearGeometry"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод Surface. Получает приближённую или эквивалентную некриволинейную версию этой геометрии, используя допуск по умолчанию."
type: docs
weight: 40
url: /ru/net/aspose.gis.geometries/surface/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry_2}

Возвращает приближённую или эквивалентную не‑криволинейную версию этой геометрии, используя значение `tolerance` по умолчанию.

```csharp
public IPolygon ToLinearGeometry()
```

### Возвращаемое значение

`[`IPolygon`](../../ipolygon/)` который приближает или эквивалентен этому `ISurface`. Это эквивалент [`ToLinearGeometry`](../../isurface/tolineargeometry/) с допуском по умолчанию `tolerance`. Значение `tolerance` по умолчанию зависит от [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) этой геометрии:  Для проецируемой СК допускается 0.001 метра (в единицах СК)  Для географической СК допускается `1e-5` градусов (в единицах СК)  Для неизвестной СК допускается `1e-5`  Подробнее о применяемых преобразованиях см. спецификацию [`ToLinearGeometry`](../../isurface/tolineargeometry/).

### Исключения

| исключение | условие |
| --- | --- |
| InvalidOperationException | Эта геометрия недействительна таким образом, что операция не может быть выполнена. |

### См. также

* interface [IPolygon](../../ipolygon/)
* class [Surface](../)
* namespace [Aspose.Gis.Geometries](../../surface/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_3}

Возвращает приближённую или эквивалентную не‑криволинейную версию этой геометрии, используя указанное значение `tolerance`.

```csharp
public IPolygon ToLinearGeometry(double tolerance)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| допуск | Double | Значение `tolerance`, которое следует использовать. Результат гарантированно будет находиться на расстоянии менее `tolerance` от кривой геометрии, если только количество точек, необходимое для линеаризации геометрии, не превысит максимальное количество на квадрант, в настоящее время равное 10000 точек. |

### Возвращаемое значение

`[`IPolygon`](../../ipolygon/)` который приближает или эквивалентен этому `ISurface`:  Если этот объект сам является [`IPolygon`](../../ipolygon/), результат эквивалентен этому объекту. Если объект не является [`IPolygon`](../../ipolygon/), он линеаризуется и создаётся [`IPolygon`](../../ipolygon/).

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` меньше или равен `0`. |
| InvalidOperationException | Эта геометрия недействительна таким образом, что операция не может быть выполнена. |

### См. также

* interface [IPolygon](../../ipolygon/)
* class [Surface](../)
* namespace [Aspose.Gis.Geometries](../../surface/)
* assembly [Aspose.GIS](../../../)


