---
title: "SimpleFill.FeatureBasedConfiguration"
second_title: "Aspose.GIS för .NET API-referens"
description: "SimpleFill‑egenskap. En återuppringning som används för att konfigurera denna symboliserare innan en funktion renderas."
type: docs
weight: 20
url: /sv/net/aspose.gis.rendering.symbolizers/simplefill/featurebasedconfiguration/
---
## SimpleFill.FeatureBasedConfiguration property

En återuppringning som används för att konfigurera denna symboliserare innan en funktion renderas.

```csharp
public Action<Feature, SimpleFill> FeatureBasedConfiguration { get; set; }
```

## Anmärkningar

Denna återuppringning anropas innan varje funktion renderas. Den accepterar en funktion som ska renderas och en klon av denna symboliserare. Genom att ändra klonens egenskaper är det möjligt att uppdatera symboliserarens beteende baserat på funktionens attribut.

### Se även

* class [Feature](../../../aspose.gis/feature/)
* class [SimpleFill](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../simplefill/)
* assembly [Aspose.GIS](../../../)


