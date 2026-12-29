---
title: "ISurface.ToLinearGeometry"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод ISurface. Получает приближённую или эквивалентную не‑криволинейную версию этой геометрии, используя допуск по умолчанию"
type: docs
weight: 30
url: /ru/net/aspose.gis.geometries/isurface/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry}

Возвращает приближённую или эквивалентную не‑криволинейную версию этой геометрии, используя значение `tolerance` по умолчанию.

```csharp
public IPolygon ToLinearGeometry()
```

### Возвращаемое значение

Объект [`IPolygon`](../../ipolygon/), который приближённо соответствует или эквивалентен этому `ISurface`. Это эквивалент `ToLinearGeometry` с параметром `tolerance` по умолчанию. Значение `tolerance` по умолчанию зависит от [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) этой геометрии:  Для проецируемой СК допуск составляет 0,001 метра (в единицах СК)  Для географической СК допуск составляет `1e-5` градусов (в единицах СК)  Для неизвестной СК допуск составляет `1e-5` Для получения более подробной информации о применяемых преобразованиях см. спецификацию `ToLinearGeometry`.

### Исключения

| исключение | условие |
| --- | --- |
| InvalidOperationException | Эта геометрия недействительна таким образом, что операция не может быть выполнена. |

### См. также

* interface [IPolygon](../../ipolygon/)
* interface [ISurface](../)
* namespace [Aspose.Gis.Geometries](../../isurface/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_1}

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
* interface [ISurface](../)
* namespace [Aspose.Gis.Geometries](../../isurface/)
* assembly [Aspose.GIS](../../../)


