---
title: "IGeometry.ToLinearGeometry"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод IGeometry. Возвращает приближённую или эквивалентную некривую версию этой геометрии, используя значение по умолчанию для допуска."
type: docs
weight: 350
url: /ru/net/aspose.gis.geometries/igeometry/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry}

Возвращает приближённую или эквивалентную не‑криволинейную версию этой геометрии, используя значение `tolerance` по умолчанию.

```csharp
public IGeometry ToLinearGeometry()
```

### Возвращаемое значение

Геометрия без криволинейных элементов. Это эквивалент `ToLinearGeometry` с параметром `tolerance` по умолчанию. Значение `tolerance` по умолчанию определяется [`SpatialReferenceSystem`](../spatialreferencesystem/) этой геометрии: Для проецированных SRS допускается 0.001 метра (в единицах SRS) Для географических SRS допускается `1e-5` градусов (в единицах SRS) Для неизвестных SRS допускается `1e-5` Для получения более подробной информации о применяемых преобразованиях см. спецификацию `ToLinearGeometry`.

### Исключения

| исключение | условие |
| --- | --- |
| InvalidOperationException | Эта геометрия недействительна таким образом, что операция не может быть выполнена. |

### См. также

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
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

Геометрия без криволинейных элементов. Применяются следующие преобразования: CircularStrings линейризуются (преобразуются в LineString'ы с указанным *tolerance*), CompoundCurves объединяются в `LineString`'ы, CurvePolygons преобразуются в Polygon'ы, MultiCurves преобразуются в MultiLineString'ы, MultiSurfaces преобразуются в MultiPolygon'ы. В результате свойство [`HasCurveGeometry`](../hascurvegeometry/) выходной геометрии равно `false`.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` меньше или равен `0`. |
| InvalidOperationException | Эта геометрия недействительна таким образом, что операция не может быть выполнена. |

### См. также

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


