---
title: "SimpleMarker.FeatureBasedConfiguration"
second_title: "Aspose.GIS för .NET API-referens"
description: "SimpleMarker egenskap. En återuppringning som används för att konfigurera denna symboliserare innan ett objekt renderas"
type: docs
weight: 20
url: /sv/net/aspose.gis.rendering.symbolizers/simplemarker/featurebasedconfiguration/
---
## SimpleMarker.FeatureBasedConfiguration property

En återuppringning som används för att konfigurera denna symboliserare innan en funktion renderas.

```csharp
public Action<Feature, SimpleMarker> FeatureBasedConfiguration { get; set; }
```

## Anmärkningar

Denna återuppringning anropas innan varje funktion renderas. Den accepterar en funktion som ska renderas och en klon av denna symboliserare. Genom att ändra klonens egenskaper är det möjligt att uppdatera symboliserarens beteende baserat på funktionens attribut.

### Se även

* class [Feature](../../../aspose.gis/feature/)
* class [SimpleMarker](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../simplemarker/)
* assembly [Aspose.GIS](../../../)


