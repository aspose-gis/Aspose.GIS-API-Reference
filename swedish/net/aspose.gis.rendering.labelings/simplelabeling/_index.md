---
title: "Class SimpleLabeling"
second_title: "Aspose.GIS för .NET API-referens"
description: "Aspose.Gis.Rendering.Labelings.SimpleLabeling class. En enkel märkning placerar etikett på varje objekt."
type: docs
weight: 4150
url: /sv/net/aspose.gis.rendering.labelings/simplelabeling/
---
## SimpleLabeling class

En enkel etikettering placerar etikett på varje funktion.

```csharp
public class SimpleLabeling : Labeling
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [SimpleLabeling](simplelabeling/#constructor)() | Initierar en ny instans av klassen `SimpleLabeling`. |
| [SimpleLabeling](simplelabeling/#constructor_1)(SimpleLabeling) | Initierar en ny instans av klassen `SimpleLabeling`. |
| [SimpleLabeling](simplelabeling/#constructor_2)(string) | Initierar en ny instans av klassen `SimpleLabeling`. |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [FeatureBasedConfiguration](../../aspose.gis.rendering.labelings/simplelabeling/featurebasedconfiguration/) { get; set; } | En återuppringning som används för att konfigurera denna märkning innan ett objekt hanteras. |
| [FontColor](../../aspose.gis.rendering.labelings/simplelabeling/fontcolor/) { get; set; } | Bestämmer färgen på texten. |
| [FontFamily](../../aspose.gis.rendering.labelings/simplelabeling/fontfamily/) { get; set; } | Typsnittsfamilj som används för att rendera text. Standardvärdet är systemberoende. |
| [FontSize](../../aspose.gis.rendering.labelings/simplelabeling/fontsize/) { get; set; } | Textens storlek. |
| [FontStyle](../../aspose.gis.rendering.labelings/simplelabeling/fontstyle/) { get; set; } | Stil som ska tillämpas på texten. |
| [GeometryExpression](../../aspose.gis.rendering.labelings/simplelabeling/geometryexpression/) { get; set; } | Tillhandahåller ett sätt att ersätta objektets geometri med en som är modifierad för märkning. Denna återuppringning anropas först efter [`FeatureBasedConfiguration`](./featurebasedconfiguration/). Standard är `null` (använd objektets geometri som den är). |
| [HaloColor](../../aspose.gis.rendering.labelings/simplelabeling/halocolor/) { get; set; } | Färgen på halo (kontur) runt texten. |
| [HaloSize](../../aspose.gis.rendering.labelings/simplelabeling/halosize/) { get; set; } | Storleken på halo (kontur) runt texten. |
| [LabelAttribute](../../aspose.gis.rendering.labelings/simplelabeling/labelattribute/) { get; set; } | Attributnamn att använda som källa för etiketter. Ignoreras om [`LabelExpression`](./labelexpression/) är angivet. Antingen [`LabelAttribute`](./labelattribute/) eller [`LabelExpression`](./labelexpression/) måste vara angivet före rendering; annars kastas InvalidOperationException. |
| [LabelExpression](../../aspose.gis.rendering.labelings/simplelabeling/labelexpression/) { get; set; } | Tillhandahåller ett sätt att anpassa och formatera etiketttext. Om angivet åsidosätter det [`LabelAttribute`](./labelattribute/). Antingen [`LabelAttribute`](./labelattribute/) eller [`LabelExpression`](./labelexpression/) måste vara angivet före rendering; annars kastas InvalidOperationException. |
| [MultipartMode](../../aspose.gis.rendering.labelings/simplelabeling/multipartmode/) { get; set; } | Anger renderingsbeteende för multipart-geometrier. Standard är All. |
| [Placement](../../aspose.gis.rendering.labelings/simplelabeling/placement/) { get; set; } | Etikettplacering anger hur etiketter placeras i förhållande till objektets geometrier. |
| [Priority](../../aspose.gis.rendering.labelings/simplelabeling/priority/) { get; set; } | Anger prioriteten för denna etikett om den överlappar med en annan etikett. Etiketten med lägre prioritet renderas inte. Standard är 1000. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [Clone](../../aspose.gis.rendering.labelings/simplelabeling/clone/)() | Klonar detta objekt. |

### Se även

* class [Labeling](../labeling/)
* namespace [Aspose.Gis.Rendering.Labelings](../../aspose.gis.rendering.labelings/)
* assembly [Aspose.GIS](../../)


