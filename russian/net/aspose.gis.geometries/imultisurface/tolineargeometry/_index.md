---
title: "IMultiSurface.ToLinearGeometry"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод IMultiSurface. Возвращает приближенную или эквивалентную некриволинейную версию этой геометрии, используя допуск по умолчанию"
type: docs
weight: 20
url: /ru/net/aspose.gis.geometries/imultisurface/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry}

Возвращает приближённую или эквивалентную не‑криволинейную версию этой геометрии, используя значение `tolerance` по умолчанию.

```csharp
public IMultiPolygon ToLinearGeometry()
```

### Возвращаемое значение

[`IMultiPolygon`](../../imultipolygon/) который приближён или эквивалентен этому [`IMultiSurface`](../). Это эквивалент `ToLinearGeometry` с допуском по умолчанию. Значение допуска по умолчанию зависит от [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) этой геометрии:  Для проецируемой СРС допуск составляет 0.001 метра (в единицах СРС)  Для географической СРС допуск равен `1e-5` градусов (в единицах СРС)  Для неизвестной СРС допуск равен `1e-5`  Для получения более подробной информации о применяемых преобразованиях см. спецификацию `ToLinearGeometry`.

### Исключения

| исключение | условие |
| --- | --- |
| InvalidOperationException | Эта геометрия недействительна таким образом, что операция не может быть выполнена. |

### См. также

* interface [IMultiPolygon](../../imultipolygon/)
* interface [IMultiSurface](../)
* namespace [Aspose.Gis.Geometries](../../imultisurface/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_1}

Возвращает приближённую или эквивалентную не‑криволинейную версию этой геометрии, используя указанное значение `tolerance`.

```csharp
public IMultiPolygon ToLinearGeometry(double tolerance)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| допуск | Double | Значение `tolerance`, которое следует использовать. Результат гарантированно будет находиться на расстоянии менее `tolerance` от кривой геометрии, если только количество точек, необходимое для линеаризации геометрии, не превысит максимальное количество на квадрант, в настоящее время равное 10000 точек. |

### Возвращаемое значение

Объект [`IMultiPolygon`](../../imultipolygon/), который приближён или эквивалентен этому [`IMultiSurface`](../):  Если этот объект является самим [`IMultiPolygon`](../../imultipolygon/), результат эквивалентен этому объекту. Если этот объект не является [`IMultiPolygon`](../../imultipolygon/) — все поверхности линеаризуются, и создаётся новый `IMultiPolygon`.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` меньше или равен `0`. |
| InvalidOperationException | Эта геометрия недействительна таким образом, что операция не может быть выполнена. |

### См. также

* interface [IMultiPolygon](../../imultipolygon/)
* interface [IMultiSurface](../)
* namespace [Aspose.Gis.Geometries](../../imultisurface/)
* assembly [Aspose.GIS](../../../)


