---
title: "Geometry.AsBinary"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод Geometry. Преобразует эту геометрию в её представление WellKnown Binary"
type: docs
weight: 110
url: /ru/net/aspose.gis.geometries/geometry/asbinary/
---
## AsBinary() {#asbinary}

Преобразует эту геометрию в её представление Well-Known Binary.

```csharp
public byte[] AsBinary()
```

### Возвращаемое значение

Представление Well-Known Binary этой геометрии.

## Примечания

Вывод этого метода находится в варианте Iso WKB.

### См. также

* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## AsBinary(WkbVariant) {#asbinary_1}

Преобразует эту геометрию в её представление Well-Known Binary.

```csharp
public byte[] AsBinary(WkbVariant variant)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| вариант | WkbVariant | Вариант Well-Known Binary для использования. |

### Возвращаемое значение

Представление Well-Known Binary этой геометрии.

### Исключения

| исключение | условие |
| --- | --- |
| NotSupportedException | Геометрию нельзя представить в запрошенном варианте WKB. В настоящее время это происходит, когда [`HasCurveGeometry`](../hascurvegeometry/) геометрии равно `true` и вариант WKB — SimpleFeatureAccessOutdated. |
| ArgumentOutOfRangeException | *variant* не является допустимым [`WkbVariant`](../../wkbvariant/). |

### См. также

* enum [WkbVariant](../../wkbvariant/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


