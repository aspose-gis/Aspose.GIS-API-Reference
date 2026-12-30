---
title: "Enum SpatialReferenceSystemType"
second_title: "Aspose.GIS för .NET API-referens"
description: "Aspose.Gis.SpatialReferencing.SpatialReferenceSystemType enum. Representerar typ av rumsligt referenssystem"
type: docs
weight: 4720
url: /sv/net/aspose.gis.spatialreferencing/spatialreferencesystemtype/
---
## SpatialReferenceSystemType enumeration

Representerar typ av rumsligt referenssystem.

```csharp
public enum SpatialReferenceSystemType
```

### Värden

| Namn | Värde | Beskrivning |
| --- | --- | --- |
| Unknown | `0` | Standardvärde. Kan returneras från [`Type`](../spatialreferencesystem/type/) om detta är ett sammansatt SRS med en ogiltig kombination av underliggande SRS:er. Se [`IsCompound`](../spatialreferencesystem/iscompound/). |
| Geographic | `1` | Geografiskt SRS är baserat på vinkelbaserad longitud och vinkelbaserad latitud. Geografiskt SRS kan konverteras till [`GeographicSpatialReferenceSystem`](../geographicspatialreferencesystem/) via metoden [`AsGeographic`](../spatialreferencesystem/asgeographic/). |
| Geocentric | `2` | Geocentriskt SRS är ett tredimensionellt kartesiskt SRS med ursprung i jordens centrum. Geocentriskt SRS kan konverteras till [`GeocentricSpatialReferenceSystem`](../geocentricspatialreferencesystem/) via metoden [`AsGeocentric`](../spatialreferencesystem/asgeocentric/). |
| Projected | `3` | Projicerat SRS är baserat på linjär X och linjär Y. Det är resultatet av att applicera en projektion på ett geografiskt SRS. Projicerat SRS kan konverteras till [`ProjectedSpatialReferenceSystem`](../projectedspatialreferencesystem/) via metoden [`AsProjected`](../spatialreferencesystem/asprojected/). |
| Vertical | `4` | Vertikalt SRS beskriver en linjär höjdkordinat. Vertikalt SRS kan konverteras till [`VerticalSpatialReferenceSystem`](../verticalspatialreferencesystem/) via metoden [`AsVertical`](../spatialreferencesystem/asvertical/). |
| Local | `5` | Lokalt SRS relaterar koordinater till något objekt, annat än jorden. Lokalt SRS kan konverteras till [`LocalSpatialReferenceSystem`](../localspatialreferencesystem/) via metoden [`AsLocal`](../spatialreferencesystem/aslocal/). |

### Se även

* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


