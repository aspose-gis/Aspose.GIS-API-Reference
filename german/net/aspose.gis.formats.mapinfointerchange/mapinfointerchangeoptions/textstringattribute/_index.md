---
title: "MapInfoInterchangeOptions.TextStringAttribute"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "MapInfoInterchangeOptions Eigenschaft. Gibt den Namen des Attributs an, das den Text eines Text‑grafischen Objekts darstellt"
type: docs
weight: 20
url: /de/net/aspose.gis.formats.mapinfointerchange/mapinfointerchangeoptions/textstringattribute/
---
## MapInfoInterchangeOptions.TextStringAttribute property

Gibt den Namen des Attributs an, das den Text des grafischen Objekts 'Text' darstellt.

```csharp
public string TextStringAttribute { get; set; }
```

## Bemerkungen

Das MapInfo Interchange Format spezifiziert ein grafisches Objekt vom Typ 'Text'. Das 'Text'-grafische Objekt stellt ein Etikett auf einer Karte dar. Wir exportieren 'Text'-grafische Objekte als ein [`Feature`](../../../aspose.gis/feature/) mit einer [`Polygon`](../../../aspose.gis.geometries/polygon/) Geometrie, die das Etikett begrenzt. Der Text des Etiketts wird als [`FeatureAttribute`](../../../aspose.gis/featureattribute/) exportiert. Diese Eigenschaft gibt den Namen des Attributs an, das zum Exportieren des Textes des Etiketts verwendet wird. Standardwert ist `"textstring"`.

### Siehe auch

* class [MapInfoInterchangeOptions](../)
* namespace [Aspose.Gis.Formats.MapInfoInterchange](../../mapinfointerchangeoptions/)
* assembly [Aspose.GIS](../../../)


