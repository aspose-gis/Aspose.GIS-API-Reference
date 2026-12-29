---
title: "Интерфейс ICompoundCurve"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Интерфейс Aspose.Gis.Geometries.ICompoundCurve. Кривая, представляющая последовательность смежных кривых, так что соседние кривые соединяются в их конечных точках"
type: docs
weight: 2750
url: /ru/net/aspose.gis.geometries/icompoundcurve/
---
## ICompoundCurve interface

Кривая, представляющая последовательность смежных кривых, при этом соседние кривые соединяются в конечных точках.

```csharp
public interface ICompoundCurve : ICurve, IEnumerable<ICurve>, IEquatable<ICompoundCurve>
```

## Свойства

| Имя | Описание |
| --- | --- |
| [Count](../../aspose.gis.geometries/icompoundcurve/count/) { get; } | Получает количество кривых в `ICompoundCurve`. |
| [Item](../../aspose.gis.geometries/icompoundcurve/item/) { get; } | Возвращает [`ICurve`](../icurve/) по указанному индексу. |

## Методы

| Имя | Описание |
| --- | --- |
| [ToEditable](../../aspose.gis.geometries/icompoundcurve/toeditable/)() | Получает редактируемую копию этой геометрии. |

### См. также

* interface [ICurve](../icurve/)
* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)


