---
title: "Klass FeatureAttributeCollection"
second_title: "Aspose.GIS för .NET API-referens"
description: "Aspose.Gis.FeatureAttributeCollection-klass. En FeatureAttributeCollection definierar vilka attribut som är tillgängliga för ett Feature"
type: docs
weight: 1640
url: /sv/net/aspose.gis/featureattributecollection/
---
## FeatureAttributeCollection class

En `FeatureAttributeCollection` definierar vilka attribut som är tillgängliga för en [`Feature`](../feature/).

```csharp
public sealed class FeatureAttributeCollection : IEnumerable<FeatureAttribute>
```

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [Count](../../aspose.gis/featureattributecollection/count/) { get; } | Hämtar antalet attribut i en [`Feature`](../feature/). |
| [IsLocked](../../aspose.gis/featureattributecollection/islocked/) { get; } | Hämtar ett värde som indikerar om denna attributsamling är låst. |
| [Item](../../aspose.gis/featureattributecollection/item/) { get; set; } | Hämtar eller anger [`FeatureAttribute`](../featureattribute/) på det angivna indexet. |
| [Item](../../aspose.gis/featureattributecollection/item/) { get; } | Hämtar eller anger [`FeatureAttribute`](../featureattribute/) med ett specificerat namn. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [Add](../../aspose.gis/featureattributecollection/add/)(FeatureAttribute) | Lägger till ett attribut i samlingen. |
| [Contains](../../aspose.gis/featureattributecollection/contains/)(string) | Bestämmer om attributsamlingen innehåller ett attribut med det angivna namnet. |
| [GetEnumerator](../../aspose.gis/featureattributecollection/getenumerator/)() | Returnerar en enumerator som itererar genom samlingen. |
| [IndexOf](../../aspose.gis/featureattributecollection/indexof/)(string) | Söker efter attributet och returnerar dess nollbaserade index. |
| [Lock](../../aspose.gis/featureattributecollection/lock/)() | Låser denna attributsamling för att förhindra ytterligare ändringar. |
| [Remove](../../aspose.gis/featureattributecollection/remove/#remove)(int) | Tar bort attributet från samlingen. |
| [Remove](../../aspose.gis/featureattributecollection/remove/#remove_1)(string) | Tar bort attributet från samlingen. |

### Se även

* class [FeatureAttribute](../featureattribute/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


