---
title: "Curve.ToLinearGeometry"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод Curve. Возвращает приближённую или эквивалентную некривую версию этой геометрии с использованием допуска по умолчанию"
type: docs
weight: 70
url: /ru/net/aspose.gis.geometries/curve/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry_2}

Возвращает приближённую или эквивалентную не‑криволинейную версию этой геометрии, используя значение `tolerance` по умолчанию.

```csharp
public ILineString ToLinearGeometry()
```

### Возвращаемое значение

Объект [`ILineString`](../../ilinestring/), который приближён или эквивалентен этой кривой. Это эквивалент [`ToLinearGeometry`](../../icurve/tolineargeometry/) с параметром по умолчанию `tolerance`. Значение `tolerance` по умолчанию зависит от [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) этой геометрии:  Для проецированных СРС допускается 0.001 метра (в единицах СРС)  Для географических СРС допускается `1e-5` градусов (в единицах СРС)  Для неизвестных СРС допускается `1e-5` Для получения более подробной информации о применяемых преобразованиях см. спецификацию [`ToLinearGeometry`](../../icurve/tolineargeometry/).

### Исключения

| исключение | условие |
| --- | --- |
| InvalidOperationException | Эта геометрия недействительна таким образом, что операция не может быть выполнена. |

### См. также

* interface [ILineString](../../ilinestring/)
* class [Curve](../)
* namespace [Aspose.Gis.Geometries](../../curve/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_3}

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
* class [Curve](../)
* namespace [Aspose.Gis.Geometries](../../curve/)
* assembly [Aspose.GIS](../../../)


