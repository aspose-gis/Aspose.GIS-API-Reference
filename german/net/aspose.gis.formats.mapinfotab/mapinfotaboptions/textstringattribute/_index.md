---
title: "MapInfoTabOptions.TextStringAttribute"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "MapInfoTabOptions-Eigenschaft. Gibt den Namen des Attributs an, das den Text des grafischen Objekts 'Text' darstellt."
type: docs
weight: 40
url: /de/net/aspose.gis.formats.mapinfotab/mapinfotaboptions/textstringattribute/
---
## MapInfoTabOptions.TextStringAttribute property

Gibt den Namen des Attributs an, das den Text des grafischen Objekts 'Text' darstellt.

```csharp
public string TextStringAttribute { get; set; }
```

## Bemerkungen

Das MapInfo-Tab-Format definiert ein grafisches Objekt vom Typ 'Text'. Das grafische Objekt 'Text' stellt ein Etikett auf einer Karte dar. Wir exportieren 'Text'-grafische Objekte als ein [`Feature`](../../../aspose.gis/feature/) mit einer [`Polygon`](../../../aspose.gis.geometries/polygon/) Geometrie, die das Etikett begrenzt. Der Text des Etiketts wird als [`FeatureAttribute`](../../../aspose.gis/featureattribute/) exportiert. Diese Eigenschaft gibt den Namen des Attributs an, das zum Exportieren des Textes des Etiketts verwendet wird. Der Standardwert ist `"textstring"`.

### Siehe auch

* class [MapInfoTabOptions](../)
* namespace [Aspose.Gis.Formats.MapInfoTab](../../mapinfotaboptions/)
* assembly [Aspose.GIS](../../../)


