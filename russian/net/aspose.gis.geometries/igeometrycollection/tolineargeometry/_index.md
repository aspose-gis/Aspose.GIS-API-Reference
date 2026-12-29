---
title: "IGeometryCollection.ToLinearGeometry"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод IGeometryCollection. Возвращает приближённую или эквивалентную некривую версию этой геометрии с использованием допуска по умолчанию."
type: docs
weight: 60
url: /ru/net/aspose.gis.geometries/igeometrycollection/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry}

Возвращает приближённую или эквивалентную не‑криволинейную версию этой геометрии, используя значение `tolerance` по умолчанию.

```csharp
public IGeometryCollection ToLinearGeometry()
```

### Возвращаемое значение

Геометрия, не содержащая кривых. Это эквивалент `ToLinearGeometry` с параметром по умолчанию `tolerance`. Значение `tolerance` по умолчанию зависит от [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) этой геометрии:  Для проецированных СРС допускается 0.001 метра (в единицах СРС)  Для географических СРС допускается `1e-5` градусов (в единицах СРС)  Для неизвестных СРС допускается `1e-5` Для получения более подробной информации о применяемых преобразованиях см. спецификацию `ToLinearGeometry`.

### Исключения

| исключение | условие |
| --- | --- |
| InvalidOperationException | Эта геометрия недействительна таким образом, что операция не может быть выполнена. |

### См. также

* interface [IGeometryCollection](../)
* namespace [Aspose.Gis.Geometries](../../igeometrycollection/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_1}

Возвращает приближённую или эквивалентную не‑криволинейную версию этой геометрии, используя указанное значение `tolerance`.

```csharp
public IGeometryCollection ToLinearGeometry(double tolerance)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| допуск | Double | Значение `tolerance`, которое следует использовать. Результат гарантированно будет находиться на расстоянии менее `tolerance` от кривой геометрии, если только количество точек, необходимое для линеаризации геометрии, не превысит максимальное количество на квадрант, в настоящее время равное 10000 точек. |

### Возвращаемое значение

Геометрия, не содержащая кривых геометрий. Применяются следующие преобразования: CircularStrings линейризуются (преобразуются в LineString с указанным *tolerance*), CompoundCurves объединяются в `LineString`s, CurvePolygons преобразуются в Polygons, MultiCurves преобразуются в MultiCurves, MultiSurfaces преобразуются в MultiPolygons. В результате свойство [`HasCurveGeometry`](../../igeometry/hascurvegeometry/) выходной геометрии равно `false`.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` меньше или равен `0`. |
| InvalidOperationException | Эта геометрия недействительна таким образом, что операция не может быть выполнена. |

### См. также

* interface [IGeometryCollection](../)
* namespace [Aspose.Gis.Geometries](../../igeometrycollection/)
* assembly [Aspose.GIS](../../../)


