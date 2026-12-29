---
title: "Class SimpleLabeling"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Classe Aspose.Gis.Rendering.Labelings.SimpleLabeling. Un'etichettatura semplice posiziona un'etichetta su ogni feature"
type: docs
weight: 4150
url: /it/net/aspose.gis.rendering.labelings/simplelabeling/
---
## SimpleLabeling class

Un'etichettatura semplice posiziona l'etichetta su ogni feature.

```csharp
public class SimpleLabeling : Labeling
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [SimpleLabeling](simplelabeling/#constructor)() | Inizializza una nuova istanza della classe `SimpleLabeling`. |
| [SimpleLabeling](simplelabeling/#constructor_1)(SimpleLabeling) | Inizializza una nuova istanza della classe `SimpleLabeling`. |
| [SimpleLabeling](simplelabeling/#constructor_2)(string) | Inizializza una nuova istanza della classe `SimpleLabeling`. |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [FeatureBasedConfiguration](../../aspose.gis.rendering.labelings/simplelabeling/featurebasedconfiguration/) { get; set; } | Una callback utilizzata per configurare questa etichettatura prima di gestire una feature. |
| [FontColor](../../aspose.gis.rendering.labelings/simplelabeling/fontcolor/) { get; set; } | Determina il colore del testo. |
| [FontFamily](../../aspose.gis.rendering.labelings/simplelabeling/fontfamily/) { get; set; } | Famiglia di caratteri da usare per renderizzare il testo. Il valore predefinito dipende dal sistema. |
| [FontSize](../../aspose.gis.rendering.labelings/simplelabeling/fontsize/) { get; set; } | Dimensione del testo. |
| [FontStyle](../../aspose.gis.rendering.labelings/simplelabeling/fontstyle/) { get; set; } | Stile da applicare al testo. |
| [GeometryExpression](../../aspose.gis.rendering.labelings/simplelabeling/geometryexpression/) { get; set; } | Fornisce un modo per sostituire la geometria della feature con una modificata per l'etichettatura. Questa callback viene invocata per la prima volta dopo [`FeatureBasedConfiguration`](./featurebasedconfiguration/). Il valore predefinito è `null` (usa la geometria della feature così com'è). |
| [HaloColor](../../aspose.gis.rendering.labelings/simplelabeling/halocolor/) { get; set; } | Colore dell'aura (tratto) attorno al testo. |
| [HaloSize](../../aspose.gis.rendering.labelings/simplelabeling/halosize/) { get; set; } | Dimensione dell'aura (tratto) attorno al testo. |
| [LabelAttribute](../../aspose.gis.rendering.labelings/simplelabeling/labelattribute/) { get; set; } | Nome dell'attributo da usare come fonte delle etichette. Ignorato se [`LabelExpression`](./labelexpression/) è impostato. È necessario impostare o [`LabelAttribute`](./labelattribute/) o [`LabelExpression`](./labelexpression/) prima del rendering; altrimenti viene sollevata InvalidOperationException. |
| [LabelExpression](../../aspose.gis.rendering.labelings/simplelabeling/labelexpression/) { get; set; } | Fornisce un modo per personalizzare e formattare il testo dell'etichetta. Se impostato, sovrascrive [`LabelAttribute`](./labelattribute/). È necessario impostare o [`LabelAttribute`](./labelattribute/) o [`LabelExpression`](./labelexpression/) prima del rendering; altrimenti viene sollevata InvalidOperationException. |
| [MultipartMode](../../aspose.gis.rendering.labelings/simplelabeling/multipartmode/) { get; set; } | Specifica il comportamento di rendering per geometrie multipart. Il valore predefinito è All. |
| [Placement](../../aspose.gis.rendering.labelings/simplelabeling/placement/) { get; set; } | Il posizionamento delle etichette specifica come le etichette sono posizionate rispetto alle geometrie della feature. |
| [Priority](../../aspose.gis.rendering.labelings/simplelabeling/priority/) { get; set; } | Indica la priorità di questa etichetta nel caso si sovrapponga a un'altra etichetta. L'etichetta con priorità più bassa non viene renderizzata. Il valore predefinito è 1000. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| [Clone](../../aspose.gis.rendering.labelings/simplelabeling/clone/)() | Clona questa istanza. |

### Vedi anche

* class [Labeling](../labeling/)
* namespace [Aspose.Gis.Rendering.Labelings](../../aspose.gis.rendering.labelings/)
* assembly [Aspose.GIS](../../)


