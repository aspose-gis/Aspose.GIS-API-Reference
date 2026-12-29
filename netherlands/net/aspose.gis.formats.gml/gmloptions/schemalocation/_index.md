---
title: "GmlOptions.SchemaLocation"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "GmlOptions eigenschap. Door spaties gescheiden lijst van URI-paren. De eerste URI in elk paar is een URI van de namespace, de tweede URI is een pad naar het XML-schema van de namespace. Indien ingesteld op null zal GmlDriver proberen schemaLocation te lezen vanuit het root‑element van het document. Standaard is null"
type: docs
weight: 50
url: /nl/net/aspose.gis.formats.gml/gmloptions/schemalocation/
---
## GmlOptions.SchemaLocation property

Door spaties gescheiden lijst van URI-paren. De eerste URI in elk paar is een URI van de namespace, de tweede URI is een pad naar het XML‑schema van de namespace. Indien ingesteld op `null`, [`GmlDriver`](../../gmldriver/) zal proberen schemaLocation te lezen vanuit het root‑element van het document. Standaard is `null`.

```csharp
public string SchemaLocation { get; set; }
```

## Opmerkingen

Aspose.GIS gebruikt het XML‑schema van een GML‑bestand om een [`FeatureAttributeCollection`](../../../aspose.gis/featureattributecollection/) te maken. Standaard wordt de schemalocatie gehaald uit het schemaLocation‑attribuut. Als dit attribuut ontbreekt of naar een ongeldige locatie wijst, zal Aspose.GIS het GML‑bestand niet kunnen lezen. In dat geval - stel deze optie in, zodat Aspose.GIS het schema kan laden.

## Voorbeelden

"http://site.com/namespace http://site.com/schema.xsd"

### Zie ook

* class [GmlOptions](../)
* namespace [Aspose.Gis.Formats.Gml](../../gmloptions/)
* assembly [Aspose.GIS](../../../)


