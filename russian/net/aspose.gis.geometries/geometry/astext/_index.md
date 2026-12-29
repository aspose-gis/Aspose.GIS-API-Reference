---
title: "Geometry.AsText"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод Geometry. Переводит эту геометрию в её представление WellKnown Text"
type: docs
weight: 130
url: /ru/net/aspose.gis.geometries/geometry/astext/
---
## AsText() {#astext}

Преобразует эту геометрию в её представление Well-Known Text.

```csharp
public string AsText()
```

### Возвращаемое значение

Представление этой геометрии в формате Well-Known Text.

## Примечания

Вывод этого метода находится в варианте Iso WKT. Формат чисел по умолчанию — [`General`](../../../aspose.gis/numericformat/general/) (с точностью "0").

### См. также

* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## AsText(WktVariant) {#astext_1}

Преобразует эту геометрию в её представление Well-Known Text.

```csharp
public string AsText(WktVariant variant)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| вариант | WktVariant | Вариант Well-Known Text для использования. |

### Возвращаемое значение

Представление этой геометрии в формате Well-Known Text.

### Исключения

| исключение | условие |
| --- | --- |
| NotSupportedException | Геометрия не может быть представлена в запрошенном варианте WKT. В настоящее время это происходит, когда свойство [`HasCurveGeometry`](../hascurvegeometry/) геометрии равно `true` и вариант WKT — SimpleFeatureAccessOutdated. |
| ArgumentOutOfRangeException | *variant* не является допустимым [`WktVariant`](../../wktvariant/). |

## Примечания

Формат чисел по умолчанию — [`General`](../../../aspose.gis/numericformat/general/) (с точностью "0").

### См. также

* enum [WktVariant](../../wktvariant/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## AsText(WktVariant, NumericFormat) {#astext_2}

Преобразует эту геометрию в её представление Well-Known Text.

```csharp
public string AsText(WktVariant variant, NumericFormat format)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| вариант | WktVariant | Вариант Well-Known Text для использования. |
| format | NumericFormat | Формат координат для преобразования в строку. Смотрите [`NumericFormat`](../../../aspose.gis/numericformat/) для получения. |

### Возвращаемое значение

Представление этой геометрии в формате Well-Known Text.

### Исключения

| исключение | условие |
| --- | --- |
| NotSupportedException | Геометрия не может быть представлена в запрошенном варианте WKT. В настоящее время это происходит, когда свойство [`HasCurveGeometry`](../hascurvegeometry/) геометрии равно `true` и вариант WKT — SimpleFeatureAccessOutdated. |
| ArgumentOutOfRangeException | *variant* не является допустимым [`WktVariant`](../../wktvariant/). |

### См. также

* enum [WktVariant](../../wktvariant/)
* class [NumericFormat](../../../aspose.gis/numericformat/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


