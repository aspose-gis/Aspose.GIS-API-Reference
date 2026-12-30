---
title: "SimpleLine.FeatureBasedConfiguration"
second_title: "Aspose.GIS för .NET API-referens"
description: "SimpleLine property. En återuppringning som används för att konfigurera denna symboliserare innan ett feature renderas."
type: docs
weight: 60
url: /sv/net/aspose.gis.rendering.symbolizers/simpleline/featurebasedconfiguration/
---
## SimpleLine.FeatureBasedConfiguration property

En återuppringning som används för att konfigurera denna symboliserare innan en funktion renderas.

```csharp
public Action<Feature, SimpleLine> FeatureBasedConfiguration { get; set; }
```

## Anmärkningar

Denna återuppringning anropas innan varje funktion renderas. Den accepterar en funktion som ska renderas och en klon av denna symboliserare. Genom att ändra klonens egenskaper är det möjligt att uppdatera symboliserarens beteende baserat på funktionens attribut.

### Se även

* class [Feature](../../../aspose.gis/feature/)
* class [SimpleLine](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../simpleline/)
* assembly [Aspose.GIS](../../../)


