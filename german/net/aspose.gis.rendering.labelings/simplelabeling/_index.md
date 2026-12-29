---
title: "Klasse SimpleLabeling"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Aspose.Gis.Rendering.Labelings.SimpleLabeling class. Eine einfache Beschriftung platziert Beschriftungen auf jedem Feature."
type: docs
weight: 4150
url: /de/net/aspose.gis.rendering.labelings/simplelabeling/
---
## SimpleLabeling class

Eine einfache Beschriftung platziert ein Label auf jedem Feature.

```csharp
public class SimpleLabeling : Labeling
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [SimpleLabeling](simplelabeling/#constructor)() | Initialisiert eine neue Instanz der `SimpleLabeling`-Klasse. |
| [SimpleLabeling](simplelabeling/#constructor_1)(SimpleLabeling) | Initialisiert eine neue Instanz der `SimpleLabeling`-Klasse. |
| [SimpleLabeling](simplelabeling/#constructor_2)(string) | Initialisiert eine neue Instanz der `SimpleLabeling`-Klasse. |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [FeatureBasedConfiguration](../../aspose.gis.rendering.labelings/simplelabeling/featurebasedconfiguration/) { get; set; } | Ein Callback, der verwendet wird, um diese Beschriftung vor der Verarbeitung eines Features zu konfigurieren. |
| [FontColor](../../aspose.gis.rendering.labelings/simplelabeling/fontcolor/) { get; set; } | Bestimmt die Farbe des Textes. |
| [FontFamily](../../aspose.gis.rendering.labelings/simplelabeling/fontfamily/) { get; set; } | Schriftfamilie, die zum Rendern des Textes verwendet wird. Der Standardwert ist systemabhängig. |
| [FontSize](../../aspose.gis.rendering.labelings/simplelabeling/fontsize/) { get; set; } | Größe des Textes. |
| [FontStyle](../../aspose.gis.rendering.labelings/simplelabeling/fontstyle/) { get; set; } | Stil, der auf den Text angewendet wird. |
| [GeometryExpression](../../aspose.gis.rendering.labelings/simplelabeling/geometryexpression/) { get; set; } | Bietet eine Möglichkeit, die Feature-Geometrie durch eine für die Beschriftung modifizierte zu ersetzen. Dieser Callback wird erstmals nach [`FeatureBasedConfiguration`](./featurebasedconfiguration/) aufgerufen. Standard ist `null` (verwendet die Feature-Geometrie unverändert). |
| [HaloColor](../../aspose.gis.rendering.labelings/simplelabeling/halocolor/) { get; set; } | Farbe des Halos (Strich) um den Text. |
| [HaloSize](../../aspose.gis.rendering.labelings/simplelabeling/halosize/) { get; set; } | Größe des Halos (Strich) um den Text. |
| [LabelAttribute](../../aspose.gis.rendering.labelings/simplelabeling/labelattribute/) { get; set; } | Attributname, der als Quelle für Beschriftungen verwendet wird. Ignoriert, wenn [`LabelExpression`](./labelexpression/) gesetzt ist. Entweder [`LabelAttribute`](./labelattribute/) oder [`LabelExpression`](./labelexpression/) muss vor dem Rendern gesetzt werden; andernfalls wird eine InvalidOperationException ausgelöst. |
| [LabelExpression](../../aspose.gis.rendering.labelings/simplelabeling/labelexpression/) { get; set; } | Bietet eine Möglichkeit, den Beschriftungstext anzupassen und zu formatieren. Wenn gesetzt, überschreibt es [`LabelAttribute`](./labelattribute/). Entweder [`LabelAttribute`](./labelattribute/) oder [`LabelExpression`](./labelexpression/) muss vor dem Rendern gesetzt werden; andernfalls wird eine InvalidOperationException ausgelöst. |
| [MultipartMode](../../aspose.gis.rendering.labelings/simplelabeling/multipartmode/) { get; set; } | Gibt das Renderverhalten für mehrteilige Geometrien an. Standard ist Alle. |
| [Placement](../../aspose.gis.rendering.labelings/simplelabeling/placement/) { get; set; } | Die Beschriftungsplatzierung gibt an, wie Beschriftungen relativ zu den Geometrien eines Features platziert werden. |
| [Priority](../../aspose.gis.rendering.labelings/simplelabeling/priority/) { get; set; } | Gibt die Priorität dieser Beschriftung an, falls sie mit einer anderen Beschriftung überlappt. Die Beschriftung mit niedrigerer Priorität wird nicht gerendert. Standard ist 1000. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| [Clone](../../aspose.gis.rendering.labelings/simplelabeling/clone/)() | Erstellt eine Kopie dieser Instanz. |

### Siehe auch

* class [Labeling](../labeling/)
* namespace [Aspose.Gis.Rendering.Labelings](../../aspose.gis.rendering.labelings/)
* assembly [Aspose.GIS](../../)


