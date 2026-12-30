---
title: "MarkerCluster.FeaturesBasedConfiguration"
second_title: "Aspose.GIS för .NET API-referens"
description: "MarkerCluster-egenskap. En återuppringning som används för att konfigurera denna symboliserare innan en klustercentrum renderas."
type: docs
weight: 20
url: /sv/net/aspose.gis.rendering.symbolizers/markercluster/featuresbasedconfiguration/
---
## MarkerCluster.FeaturesBasedConfiguration property

Ett återanrop som används för att konfigurera denna symboliserare innan rendering av ett klustercentrum.

```csharp
public Action<IEnumerable<Feature>, MarkerCluster> FeaturesBasedConfiguration { get; set; }
```

## Anmärkningar

Denna återuppringning anropas innan varje klustercentrum renderas. Den tar emot en funktion som ska renderas och en klon av denna symboliserare. Genom att ändra egenskaperna hos klonen är det möjligt att uppdatera symboliserarens beteende baserat på funktionernas attribut.

### Se även

* class [Feature](../../../aspose.gis/feature/)
* class [MarkerCluster](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../markercluster/)
* assembly [Aspose.GIS](../../../)


