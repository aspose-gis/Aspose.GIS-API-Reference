---
title: "SimpleLabeling.FeatureBasedConfiguration"
second_title: "Aspose.GIS för .NET API-referens"
description: "SimpleLabeling-egenskap. En återuppringning som används för att konfigurera denna märkning innan en funktion hanteras."
type: docs
weight: 20
url: /sv/net/aspose.gis.rendering.labelings/simplelabeling/featurebasedconfiguration/
---
## SimpleLabeling.FeatureBasedConfiguration property

En återuppringning som används för att konfigurera denna märkning innan ett objekt hanteras.

```csharp
public Action<Feature, SimpleLabeling> FeatureBasedConfiguration { get; set; }
```

## Anmärkningar

Denna återuppringning anropas innan varje funktion märks. Den accepterar en funktion som håller på att märkas och en klon av denna märkning. Genom att ändra klonens egenskaper är det möjligt att uppdatera märkningens beteende baserat på funktionens attribut.

### Se även

* class [Feature](../../../aspose.gis/feature/)
* class [SimpleLabeling](../)
* namespace [Aspose.Gis.Rendering.Labelings](../../simplelabeling/)
* assembly [Aspose.GIS](../../../)


