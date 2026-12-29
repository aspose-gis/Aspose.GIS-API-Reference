---
title: "MapInfoInterchangeOptions.TextStringAttribute"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "MapInfoInterchangeOptions eigenschap. Specificeert de naam van het attribuut dat de tekst van het Text grafische object vertegenwoordigt"
type: docs
weight: 20
url: /nl/net/aspose.gis.formats.mapinfointerchange/mapinfointerchangeoptions/textstringattribute/
---
## MapInfoInterchangeOptions.TextStringAttribute property

Specificeert de naam van het attribuut dat de tekst van het grafische object 'Text' vertegenwoordigt.

```csharp
public string TextStringAttribute { get; set; }
```

## Opmerkingen

MapInfo Interchange Format specificeert een grafisch object van het type 'Text'. Het 'Text' grafische object vertegenwoordigt een label op een kaart. We exporteren 'Text' grafische objecten als een [`Feature`](../../../aspose.gis/feature/) met [`Polygon`](../../../aspose.gis.geometries/polygon/) geometrie die het label omsluit. De tekst van het label wordt geëxporteerd als [`FeatureAttribute`](../../../aspose.gis/featureattribute/). Deze eigenschap specificeert de naam van het attribuut dat wordt gebruikt om de tekst van het label te exporteren. Standaardwaarde is `\"textstring\"`.

### Zie ook

* class [MapInfoInterchangeOptions](../)
* namespace [Aspose.Gis.Formats.MapInfoInterchange](../../mapinfointerchangeoptions/)
* assembly [Aspose.GIS](../../../)


