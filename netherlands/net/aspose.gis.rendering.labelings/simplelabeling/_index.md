---
title: "Class SimpleLabeling"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Aspose.Gis.Rendering.Labelings.SimpleLabeling class. Een eenvoudige labeling plaatst een label op elk object"
type: docs
weight: 4150
url: /nl/net/aspose.gis.rendering.labelings/simplelabeling/
---
## SimpleLabeling class

Een eenvoudige labeling plaatst een label op elke feature.

```csharp
public class SimpleLabeling : Labeling
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [SimpleLabeling](simplelabeling/#constructor)() | Initialiseert een nieuw exemplaar van de `SimpleLabeling` class. |
| [SimpleLabeling](simplelabeling/#constructor_1)(SimpleLabeling) | Initialiseert een nieuw exemplaar van de `SimpleLabeling` class. |
| [SimpleLabeling](simplelabeling/#constructor_2)(string) | Initialiseert een nieuw exemplaar van de `SimpleLabeling` class. |

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [FeatureBasedConfiguration](../../aspose.gis.rendering.labelings/simplelabeling/featurebasedconfiguration/) { get; set; } | Een callback die wordt gebruikt om deze labeling te configureren voordat een object wordt verwerkt. |
| [FontColor](../../aspose.gis.rendering.labelings/simplelabeling/fontcolor/) { get; set; } | Bepaalt de kleur van de tekst. |
| [FontFamily](../../aspose.gis.rendering.labelings/simplelabeling/fontfamily/) { get; set; } | Lettertypefamilie om tekst weer te geven. De standaardwaarde is systeemafhankelijk. |
| [FontSize](../../aspose.gis.rendering.labelings/simplelabeling/fontsize/) { get; set; } | Grootte van de tekst. |
| [FontStyle](../../aspose.gis.rendering.labelings/simplelabeling/fontstyle/) { get; set; } | Stijl toe te passen op tekst. |
| [GeometryExpression](../../aspose.gis.rendering.labelings/simplelabeling/geometryexpression/) { get; set; } | Biedt een manier om de geometrie van het object te vervangen door een versie die is aangepast voor labeling. Deze callback wordt voor het eerst aangeroepen na [`FeatureBasedConfiguration`](./featurebasedconfiguration/) . Standaard is `null` (gebruik de objectgeometrie zoals deze is). |
| [HaloColor](../../aspose.gis.rendering.labelings/simplelabeling/halocolor/) { get; set; } | Kleur van de halo (stroke) rond de tekst. |
| [HaloSize](../../aspose.gis.rendering.labelings/simplelabeling/halosize/) { get; set; } | Grootte van de halo (stroke) rond de tekst. |
| [LabelAttribute](../../aspose.gis.rendering.labelings/simplelabeling/labelattribute/) { get; set; } | Attribuutnaam die gebruikt wordt als bron voor labels. Genegeerd als [`LabelExpression`](./labelexpression/) is ingesteld. Ofwel [`LabelAttribute`](./labelattribute/) of [`LabelExpression`](./labelexpression/) moet worden ingesteld vóór het renderen; anders wordt InvalidOperationException gegooid. |
| [LabelExpression](../../aspose.gis.rendering.labelings/simplelabeling/labelexpression/) { get; set; } | Biedt een manier om labeltekst aan te passen en op te maken. Indien ingesteld, overschrijft het [`LabelAttribute`](./labelattribute/). Ofwel [`LabelAttribute`](./labelattribute/) of [`LabelExpression`](./labelexpression/) moet worden ingesteld vóór het renderen; anders wordt InvalidOperationException gegooid. |
| [MultipartMode](../../aspose.gis.rendering.labelings/simplelabeling/multipartmode/) { get; set; } | Specificeert het rendergedrag voor multipart-geometrieën. Standaard is All. |
| [Placement](../../aspose.gis.rendering.labelings/simplelabeling/placement/) { get; set; } | Labelplaatsing specificeert hoe labels relatief ten opzichte van de geometrieën van objecten worden geplaatst. |
| [Priority](../../aspose.gis.rendering.labelings/simplelabeling/priority/) { get; set; } | Geeft de prioriteit van dit label aan voor het geval het overlapt met een ander label. Het label met een lagere prioriteit wordt niet gerenderd. Standaard is 1000. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| [Clone](../../aspose.gis.rendering.labelings/simplelabeling/clone/)() | Kloont deze instantie. |

### Zie ook

* class [Labeling](../labeling/)
* namespace [Aspose.Gis.Rendering.Labelings](../../aspose.gis.rendering.labelings/)
* assembly [Aspose.GIS](../../)


