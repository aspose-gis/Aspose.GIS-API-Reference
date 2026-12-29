---
title: "GeometryCollection.ToLinearGeometry"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод GeometryCollection. Возвращает приближённую или эквивалентную некривую версию этой геометрии, используя допуск по умолчанию"
type: docs
weight: 220
url: /ru/net/aspose.gis.geometries/geometrycollection/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry_2}

Возвращает приближённую или эквивалентную не‑криволинейную версию этой геометрии, используя значение `tolerance` по умолчанию.

```csharp
public IGeometryCollection ToLinearGeometry()
```

### Возвращаемое значение

Геометрия, не содержащая кривых геометрий. Это эквивалент [`ToLinearGeometry`](../../igeometrycollection/tolineargeometry/) с допуском по умолчанию `tolerance`. Значение `tolerance` по умолчанию зависит от [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) этой геометрии:  Для проецируемой СРС допуск составляет 0.001 метра (в единицах СРС)  Для географической СРС допуск — `1e-5` градусов (в единицах СРС)  Для неизвестной СРС допуск — `1e-5`  Подробнее о применяемых преобразованиях см. спецификацию [`ToLinearGeometry`](../../igeometrycollection/tolineargeometry/).

### Исключения

| исключение | условие |
| --- | --- |
| InvalidOperationException | Эта геометрия недействительна таким образом, что операция не может быть выполнена. |

### См. также

* interface [IGeometryCollection](../../igeometrycollection/)
* class [GeometryCollection](../)
* namespace [Aspose.Gis.Geometries](../../geometrycollection/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_3}

Возвращает приближённую или эквивалентную не‑криволинейную версию этой геометрии, используя указанное значение `tolerance`.

```csharp
public IGeometryCollection ToLinearGeometry(double tolerance)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| допуск | Double | Параметр `tolerance`, который следует использовать. Результат гарантировано отличается от кривой геометрии менее чем на `tolerance`. |

### Возвращаемое значение

Геометрия, не содержащая кривых геометрий. Применяются следующие преобразования: CircularStrings линейризуются (преобразуются в LineString с указанным *tolerance*), CompoundCurves объединяются в `LineString`s, CurvePolygons преобразуются в Polygons, MultiCurves преобразуются в MultiCurves, MultiSurfaces преобразуются в MultiPolygons. В результате свойство [`HasCurveGeometry`](../../igeometry/hascurvegeometry/) выходной геометрии равно `false`.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` меньше или равен `0`. |
| InvalidOperationException | Эта геометрия недействительна таким образом, что операция не может быть выполнена. |

### См. также

* interface [IGeometryCollection](../../igeometrycollection/)
* class [GeometryCollection](../)
* namespace [Aspose.Gis.Geometries](../../geometrycollection/)
* assembly [Aspose.GIS](../../../)


