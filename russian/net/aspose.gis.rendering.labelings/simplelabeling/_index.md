---
title: "Класс SimpleLabeling"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Класс Aspose.Gis.Rendering.Labelings.SimpleLabeling. Простая разметка размещает метку на каждом объекте."
type: docs
weight: 4150
url: /ru/net/aspose.gis.rendering.labelings/simplelabeling/
---
## SimpleLabeling class

Простая маркировка размещает метку на каждом объекте.

```csharp
public class SimpleLabeling : Labeling
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [SimpleLabeling](simplelabeling/#constructor)() | Инициализирует новый экземпляр класса `SimpleLabeling`. |
| [SimpleLabeling](simplelabeling/#constructor_1)(SimpleLabeling) | Инициализирует новый экземпляр класса `SimpleLabeling`. |
| [SimpleLabeling](simplelabeling/#constructor_2)(string) | Инициализирует новый экземпляр класса `SimpleLabeling`. |

## Свойства

| Имя | Описание |
| --- | --- |
| [FeatureBasedConfiguration](../../aspose.gis.rendering.labelings/simplelabeling/featurebasedconfiguration/) { get; set; } | Обратный вызов, используемый для настройки этой разметки перед обработкой объекта. |
| [FontColor](../../aspose.gis.rendering.labelings/simplelabeling/fontcolor/) { get; set; } | Определяет цвет текста. |
| [FontFamily](../../aspose.gis.rendering.labelings/simplelabeling/fontfamily/) { get; set; } | Семейство шрифтов, используемое для отображения текста. Значение по умолчанию зависит от системы. |
| [FontSize](../../aspose.gis.rendering.labelings/simplelabeling/fontsize/) { get; set; } | Размер текста. |
| [FontStyle](../../aspose.gis.rendering.labelings/simplelabeling/fontstyle/) { get; set; } | Стиль, применяемый к тексту. |
| [GeometryExpression](../../aspose.gis.rendering.labelings/simplelabeling/geometryexpression/) { get; set; } | Предоставляет возможность заменить геометрию объекта на модифицированную для разметки. Этот обратный вызов вызывается первым после [`FeatureBasedConfiguration`](./featurebasedconfiguration/). Значение по умолчанию — `null` (использовать исходную геометрию объекта). |
| [HaloColor](../../aspose.gis.rendering.labelings/simplelabeling/halocolor/) { get; set; } | Цвет ореола (обводки) вокруг текста. |
| [HaloSize](../../aspose.gis.rendering.labelings/simplelabeling/halosize/) { get; set; } | Размер ореола (обводки) вокруг текста. |
| [LabelAttribute](../../aspose.gis.rendering.labelings/simplelabeling/labelattribute/) { get; set; } | Имя атрибута, используемое в качестве источника меток. Игнорируется, если установлен [`LabelExpression`](./labelexpression/). Должен быть установлен либо [`LabelAttribute`](./labelattribute/), либо [`LabelExpression`](./labelexpression/) перед рендерингом; в противном случае будет выброшено InvalidOperationException. |
| [LabelExpression](../../aspose.gis.rendering.labelings/simplelabeling/labelexpression/) { get; set; } | Предоставляет возможность настраивать и форматировать текст метки. Если задан, переопределяет [`LabelAttribute`](./labelattribute/). Должен быть установлен либо [`LabelAttribute`](./labelattribute/), либо [`LabelExpression`](./labelexpression/) перед рендерингом; в противном случае будет выброшено InvalidOperationException. |
| [MultipartMode](../../aspose.gis.rendering.labelings/simplelabeling/multipartmode/) { get; set; } | Указывает поведение рендеринга для многосоставных геометрий. По умолчанию — All. |
| [Placement](../../aspose.gis.rendering.labelings/simplelabeling/placement/) { get; set; } | Размещение меток указывает, как метки располагаются относительно геометрий объектов. |
| [Priority](../../aspose.gis.rendering.labelings/simplelabeling/priority/) { get; set; } | Указывает приоритет этой метки в случае её перекрытия другой меткой. Метка с более низким приоритетом не отображается. По умолчанию — 1000. |

## Методы

| Имя | Описание |
| --- | --- |
| [Clone](../../aspose.gis.rendering.labelings/simplelabeling/clone/)() | Создаёт клон этого экземпляра. |

### См. также

* class [Labeling](../labeling/)
* namespace [Aspose.Gis.Rendering.Labelings](../../aspose.gis.rendering.labelings/)
* assembly [Aspose.GIS](../../)


