---
title: "VectorLayer.NearestTo"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод VectorLayer. Получает ближайший объект к указанной координате."
type: docs
weight: 170
url: /ru/net/aspose.gis/vectorlayer/nearestto/
---
## NearestTo(double, double) {#nearestto_1}

Получает ближайший объект к указанной координате.

```csharp
public Feature NearestTo(double x, double y)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| x | Double | X координаты. |
| y | Double | Y координаты. |

### Возвращаемое значение

Ближайший объект к указанной координате.

### См. также

* class [Feature](../../feature/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## NearestTo(IPoint) {#nearestto}

Получает ближайший объект к указанной точке.

```csharp
public Feature NearestTo(IPoint point)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| точка | IPoint | Точка. |

### Возвращаемое значение

Ближайший объект к указанной точке.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Точка равна `null`. |
| ArgumentException | Точка пуста или недействительна. |

### См. также

* class [Feature](../../feature/)
* interface [IPoint](../../../aspose.gis.geometries/ipoint/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


