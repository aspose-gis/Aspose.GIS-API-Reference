---
title: "GmlOptions.LoadSchemasFromInternet"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Proprietà GmlOptions. Determina se Aspose.GIS è autorizzato a caricare schemi XML da Internet. Se impostato su false, gli schemi con URI assoluti che non iniziano con file// non verranno caricati. Il valore predefinito è false"
type: docs
weight: 20
url: /it/net/aspose.gis.formats.gml/gmloptions/loadschemasfrominternet/
---
## GmlOptions.LoadSchemasFromInternet property

Determina se Aspose.GIS può caricare lo schema XML da Internet. Se impostato su `false`, gli schemi con URI assoluti che non iniziano con 'file://' non verranno caricati. Il valore predefinito è `false`.

```csharp
public bool LoadSchemasFromInternet { get; set; }
```

## Osservazioni

Aspose.GIS utilizza lo schema XML del file GML per creare [`FeatureAttributeCollection`](../../../aspose.gis/featureattributecollection/). I file di schema XML possono essere distribuiti insieme ai file GML o possono trovarsi su Internet. Nel primo caso, è necessario impostare questa opzione su `true` per consentire ad Aspose.GIS di caricare lo schema XML.

### Vedi anche

* class [GmlOptions](../)
* namespace [Aspose.Gis.Formats.Gml](../../gmloptions/)
* assembly [Aspose.GIS](../../../)


