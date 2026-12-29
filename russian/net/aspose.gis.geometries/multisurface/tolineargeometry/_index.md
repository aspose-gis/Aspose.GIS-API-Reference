---
title: "MultiSurface.ToLinearGeometry"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод MultiSurface. Получает приближённую или эквивалентную не‑криволинейную версию этой геометрии, используя допуск по умолчанию"
type: docs
weight: 60
url: /ru/net/aspose.gis.geometries/multisurface/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry_4}

Возвращает приближённую или эквивалентную не‑криволинейную версию этой геометрии, используя значение `tolerance` по умолчанию.

```csharp
public IMultiPolygon ToLinearGeometry()
```

### Возвращаемое значение

Объект [`IMultiPolygon`](../../imultipolygon/), который приближённо соответствует или эквивалентен этому [`IMultiSurface`](../../imultisurface/). Это эквивалент [`ToLinearGeometry`](../../imultisurface/tolineargeometry/) с параметром `tolerance` по умолчанию. Значение `tolerance` по умолчанию зависит от [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) этой геометрии:  Для проецируемой СК допуск составляет 0,001 метра (в единицах СК)  Для географической СК допуск составляет `1e-5` градусов (в единицах СК)  Для неизвестной СК допуск составляет `1e-5` Для получения более подробной информации о применяемых преобразованиях см. спецификацию [`ToLinearGeometry`](../../imultisurface/tolineargeometry/).

### Исключения

| исключение | условие |
| --- | --- |
| InvalidOperationException | Эта геометрия недействительна таким образом, что операция не может быть выполнена. |

### См. также

* interface [IMultiPolygon](../../imultipolygon/)
* class [MultiSurface](../)
* namespace [Aspose.Gis.Geometries](../../multisurface/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_5}

Возвращает приближённую или эквивалентную не‑криволинейную версию этой геометрии, используя указанное значение `tolerance`.

```csharp
public IMultiPolygon ToLinearGeometry(double tolerance)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| допуск | Double | Значение `tolerance`, которое следует использовать. Результат гарантированно будет находиться на расстоянии менее `tolerance` от кривой геометрии, если только количество точек, необходимое для линеаризации геометрии, не превысит максимальное количество на квадрант, в настоящее время равное 10000 точек. |

### Возвращаемое значение

Объект [`IMultiPolygon`](../../imultipolygon/), который приближённо соответствует или эквивалентен этому [`IMultiSurface`](../../imultisurface/):  Если этот объект сам является [`IMultiPolygon`](../../imultipolygon/), результат будет эквивалентен этому объекту. Если объект не является [`IMultiPolygon`](../../imultipolygon/), все поверхности линейризуются и создаётся новый `IMultiPolygon`.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` меньше или равен `0`. |
| InvalidOperationException | Эта геометрия недействительна таким образом, что операция не может быть выполнена. |

### См. также

* interface [IMultiPolygon](../../imultipolygon/)
* class [MultiSurface](../)
* namespace [Aspose.Gis.Geometries](../../multisurface/)
* assembly [Aspose.GIS](../../../)


