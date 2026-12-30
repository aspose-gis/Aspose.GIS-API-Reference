---
title: "MapInfoTabOptions.TextStringAttribute"
second_title: "Aspose.GIS för .NET API-referens"
description: "MapInfoTabOptions egenskap. Anger namnet på attributet som representerar texten i det grafiska objektet Text."
type: docs
weight: 40
url: /sv/net/aspose.gis.formats.mapinfotab/mapinfotaboptions/textstringattribute/
---
## MapInfoTabOptions.TextStringAttribute property

Anger namnet på attributet som representerar texten för det grafiska objektet 'Text'.

```csharp
public string TextStringAttribute { get; set; }
```

## Anmärkningar

MapInfo Tab-format specificerar ett grafiskt objekt av typen 'Text'. Det grafiska objektet 'Text' representerar en etikett på en karta. Vi exporterar 'Text'-objekt som ett [`Feature`](../../../aspose.gis/feature/) med en [`Polygon`](../../../aspose.gis.geometries/polygon/)‑geometri som omger etiketten. Texten på etiketten exporteras som ett [`FeatureAttribute`](../../../aspose.gis/featureattribute/). Denna egenskap anger namnet på attributet som används för att exportera etikettens text. Standardvärdet är `"textstring"`.

### Se även

* class [MapInfoTabOptions](../)
* namespace [Aspose.Gis.Formats.MapInfoTab](../../mapinfotaboptions/)
* assembly [Aspose.GIS](../../../)


