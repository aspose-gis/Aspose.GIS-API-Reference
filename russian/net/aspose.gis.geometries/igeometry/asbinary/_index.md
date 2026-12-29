---
title: "IGeometry.AsBinary"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод IGeometry. Преобразует эту геометрию в её представление WellKnown Binary"
type: docs
weight: 100
url: /ru/net/aspose.gis.geometries/igeometry/asbinary/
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

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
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
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


