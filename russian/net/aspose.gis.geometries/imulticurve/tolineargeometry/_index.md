---
title: "IMultiCurve.ToLinearGeometry"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод IMultiCurve. Возвращает приближённую или эквивалентную некривую версию этой геометрии, используя значение по умолчанию для `tolerance`"
type: docs
weight: 20
url: /ru/net/aspose.gis.geometries/imulticurve/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry}

Возвращает приближённую или эквивалентную не‑криволинейную версию этой геометрии, используя значение `tolerance` по умолчанию.

```csharp
public IMultiLineString ToLinearGeometry()
```

### Возвращаемое значение

[`IMultiLineString`](../../imultilinestring/) , который приближён или эквивалентен этому [`IMultiCurve`](../). Это эквивалент `ToLinearGeometry` с параметром `tolerance` по умолчанию. Значение `tolerance` по умолчанию зависит от [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) этой геометрии:  Для проецируемой СРС допускается 0.001 метра (в единицах СРС)  Для географической СРС допускается `1e-5` градусов (в единицах СРС)  Для неизвестной СРС допускается `1e-5` Для получения более подробной информации о применяемых преобразованиях см. спецификацию `ToLinearGeometry`.

### Исключения

| исключение | условие |
| --- | --- |
| InvalidOperationException | Эта геометрия недействительна таким образом, что операция не может быть выполнена. |

### См. также

* interface [IMultiLineString](../../imultilinestring/)
* interface [IMultiCurve](../)
* namespace [Aspose.Gis.Geometries](../../imulticurve/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_1}

Возвращает приближённую или эквивалентную не‑криволинейную версию этой геометрии, используя указанное значение `tolerance`.

```csharp
public IMultiLineString ToLinearGeometry(double tolerance)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| допуск | Double | Значение `tolerance`, которое следует использовать. Результат гарантированно будет находиться на расстоянии менее `tolerance` от кривой геометрии, если только количество точек, необходимое для линеаризации геометрии, не превысит максимальное количество на квадрант, в настоящее время равное 10000 точек. |

### Возвращаемое значение

Объект [`IMultiLineString`](../../imultilinestring/), который приближается или эквивалентен этому [`IMultiCurve`](../):  Если этот объект является самим [`IMultiLineString`](../../imultilinestring/), результат эквивалентен этому объекту. Если этот объект не является [`IMultiLineString`](../../imultilinestring/), все кривые линеаризуются, и создаётся новый `IMultiLineString`.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` меньше или равен `0`. |
| InvalidOperationException | Эта геометрия недействительна таким образом, что операция не может быть выполнена. |

### См. также

* interface [IMultiLineString](../../imultilinestring/)
* interface [IMultiCurve](../)
* namespace [Aspose.Gis.Geometries](../../imulticurve/)
* assembly [Aspose.GIS](../../../)


