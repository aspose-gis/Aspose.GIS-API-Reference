---
title: "MapInfoInterchangeOptions.TextStringAttribute"
second_title: "Aspose.GIS för .NET API-referens"
description: "MapInfoInterchangeOptions property. Anger namnet på attributet som representerar texten för det grafiska objektet Text"
type: docs
weight: 20
url: /sv/net/aspose.gis.formats.mapinfointerchange/mapinfointerchangeoptions/textstringattribute/
---
## MapInfoInterchangeOptions.TextStringAttribute property

Anger namnet på attributet som representerar texten för det grafiska objektet 'Text'.

```csharp
public string TextStringAttribute { get; set; }
```

## Anmärkningar

MapInfo Interchange Format specificerar ett grafiskt objekt av typen 'Text'. Det grafiska objektet 'Text' representerar en etikett på en karta. Vi exporterar 'Text' grafiska objekt som en [`Feature`](../../../aspose.gis/feature/) med [`Polygon`](../../../aspose.gis.geometries/polygon/) geometri som omger etiketten. Texten för etiketten exporteras som [`FeatureAttribute`](../../../aspose.gis/featureattribute/). Denna egenskap specificerar namnet på attributet som används för att exportera etikettens text. Standardvärdet är `\"textstring\"`.

### Se även

* class [MapInfoInterchangeOptions](../)
* namespace [Aspose.Gis.Formats.MapInfoInterchange](../../mapinfointerchangeoptions/)
* assembly [Aspose.GIS](../../../)


