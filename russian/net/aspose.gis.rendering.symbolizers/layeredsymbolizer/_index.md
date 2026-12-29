---
title: "Класс LayeredSymbolizer"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Класс Aspose.Gis.Rendering.Symbolizers.LayeredSymbolizer. Символизатор, который отображает несколько других символизаторов"
type: docs
weight: 4280
url: /ru/net/aspose.gis.rendering.symbolizers/layeredsymbolizer/
---
## LayeredSymbolizer class

Symbolizer, который отображает несколько других symbolizer'ов.

```csharp
public class LayeredSymbolizer : VectorSymbolizer, IReadOnlyList<VectorSymbolizer>
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [LayeredSymbolizer](layeredsymbolizer/#constructor)() | Создаёт новый экземпляр. |
| [LayeredSymbolizer](layeredsymbolizer/#constructor_1)(RenderingOrder) | Создаёт новый экземпляр. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Count](../../aspose.gis.rendering.symbolizers/layeredsymbolizer/count/) { get; } | Получает количество символизаторов. |
| [Item](../../aspose.gis.rendering.symbolizers/layeredsymbolizer/item/) { get; } | Получает символизатор по указанному индексу. |
| [RenderingOrder](../../aspose.gis.rendering.symbolizers/layeredsymbolizer/renderingorder/) { get; set; } | Определяет порядок рендеринга. ByFeatures — отрисовывать все символизаторы для объекта, затем переходить к следующему объекту. ByLayers — отрисовывать все объекты с символизатором, затем переходить к следующему символизатору. |

## Методы

| Имя | Описание |
| --- | --- |
| [Add](../../aspose.gis.rendering.symbolizers/layeredsymbolizer/add/)(VectorSymbolizer) | Добавляет указанный символизатор. |
| [GetEnumerator](../../aspose.gis.rendering.symbolizers/layeredsymbolizer/getenumerator/)() | Возвращает перечислитель, который проходит по элементам коллекции. |

### См. также

* class [VectorSymbolizer](../vectorsymbolizer/)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../aspose.gis.rendering.symbolizers/)
* assembly [Aspose.GIS](../../)


