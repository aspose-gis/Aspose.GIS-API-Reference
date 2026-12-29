---
title: "Geometry.ToLinearGeometry"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод Geometry. Получает приближённую или эквивалентную безкривую версию этой геометрии, используя значение tolerance по умолчанию"
type: docs
weight: 400
url: /ru/net/aspose.gis.geometries/geometry/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry}

Возвращает приближённую или эквивалентную не‑криволинейную версию этой геометрии, используя значение `tolerance` по умолчанию.

```csharp
public IGeometry ToLinearGeometry()
```

### Возвращаемое значение

Геометрия, не содержащая кривых. Это эквивалентно [`ToLinearGeometry`](../../igeometry/tolineargeometry/) с значением `tolerance` по умолчанию. Значение `tolerance` по умолчанию определяется [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) этой геометрии:  Для проецируемой СРС Tolerance равно 0.001 метра (в единицах СРС)  Для географической СРС Tolerance равно `1e-5` градусов (в единицах СРС)  Для неизвестной СРС Tolerance равно `1e-5`  Для получения более подробной информации о применяемых преобразованиях см. спецификацию [`ToLinearGeometry`](../../igeometry/tolineargeometry/).

### Исключения

| исключение | условие |
| --- | --- |
| InvalidOperationException | Эта геометрия недействительна таким образом, что операция не может быть выполнена. |

### См. также

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_1}

Возвращает приближённую или эквивалентную не‑криволинейную версию этой геометрии, используя указанное значение `tolerance`.

```csharp
public IGeometry ToLinearGeometry(double tolerance)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| допуск | Double | Значение `tolerance`, которое следует использовать. Результат гарантировано отличается от кривой геометрии менее чем на `tolerance`, если только количество точек, необходимое для линеаризации геометрии, не превышает максимальное значение на квадрант, которое в настоящее время равно 10000 точек. |

### Возвращаемое значение

Геометрия, не содержащая кривых. Применяются следующие преобразования: CircularStrings линеаризуются (преобразуются в LineStrings с указанным *tolerance*), CompoundCurves объединяются в `LineString`s, CurvePolygons преобразуются в Polygons, MultiCurves преобразуются в MultiLineStrings, MultiSurfaces преобразуются в MultiPolygons. В результате [`HasCurveGeometry`](../../igeometry/hascurvegeometry/) выходной геометрии имеет значение `false`.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` меньше или равен `0`. |
| InvalidOperationException | Эта геометрия недействительна таким образом, что операция не может быть выполнена. |

### См. также

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


