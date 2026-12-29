---
title: "ICurve.ToLinearGeometry"
second_title: "Справочник API Aspose.GIS для .NET"
description: "ICurve метод. Получает приближённую или эквивалентную некривую версию этой геометрии, используя значение по умолчанию tolerance"
type: docs
weight: 50
url: /ru/net/aspose.gis.geometries/icurve/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry}

Возвращает приближённую или эквивалентную не‑криволинейную версию этой геометрии, используя значение `tolerance` по умолчанию.

```csharp
public ILineString ToLinearGeometry()
```

### Возвращаемое значение

`[`ILineString`](../../ilinestring/)` — объект, который приближает или эквивалентен этой кривой. Это эквивалент `ToLinearGeometry` с параметром `tolerance` по умолчанию. Значение `tolerance` по умолчанию зависит от [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) этой геометрии:  Для проецируемой СК допускается 0.001 метра (в единицах СК)  Для географической СК допускается `1e-5` градусов (в единицах СК)  Для неизвестной СК допускается `1e-5`  Для получения более подробной информации о применяемых преобразованиях см. спецификацию `ToLinearGeometry`.

### Исключения

| исключение | условие |
| --- | --- |
| InvalidOperationException | Эта геометрия недействительна таким образом, что операция не может быть выполнена. |

### См. также

* interface [ILineString](../../ilinestring/)
* interface [ICurve](../)
* namespace [Aspose.Gis.Geometries](../../icurve/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_1}

Возвращает приближённую или эквивалентную не‑криволинейную версию этой геометрии, используя указанное значение `tolerance`.

```csharp
public ILineString ToLinearGeometry(double tolerance)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| допуск | Double | Значение `tolerance`, которое следует использовать. Результат гарантированно будет находиться на расстоянии менее `tolerance` от кривой геометрии, если только количество точек, необходимое для линеаризации геометрии, не превысит максимальное количество на квадрант, в настоящее время равное 10000 точек. |

### Возвращаемое значение

Объект [`ILineString`](../../ilinestring/), который приближён или эквивалентен этой кривой:  Если этот объект сам является [`ILineString`](../../ilinestring/), результат эквивалентен этому объекту. Если этот объект является [`ICircularString`](../../icircularstring/), результат — линейная аппроксимация круговой строки с указанным *tolerance*. Если этот объект является [`ICompoundCurve`](../../icompoundcurve/), все кривые из него линейзируются и затем объединяются в [`ILineString`](../../ilinestring/).

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` меньше или равен `0`. |
| InvalidOperationException | Эта геометрия недействительна таким образом, что операция не может быть выполнена. |

### См. также

* interface [ILineString](../../ilinestring/)
* interface [ICurve](../)
* namespace [Aspose.Gis.Geometries](../../icurve/)
* assembly [Aspose.GIS](../../../)


