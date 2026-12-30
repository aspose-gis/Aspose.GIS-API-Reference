---
title: "GmlOptions.LoadSchemasFromInternet"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Propiedad GmlOptions. Determina si Aspose.GIS puede cargar esquemas XML desde Internet. Si se establece en false, los esquemas con URIs absolutas que no comiencen con file// no se cargarán. El valor predeterminado es false"
type: docs
weight: 20
url: /es/net/aspose.gis.formats.gml/gmloptions/loadschemasfrominternet/
---
## GmlOptions.LoadSchemasFromInternet property

Determina si Aspose.GIS puede cargar esquemas XML desde Internet. Si se establece en `false`, los esquemas con URIs absolutas que no comiencen con 'file://' no se cargarán. El valor predeterminado es `false`.

```csharp
public bool LoadSchemasFromInternet { get; set; }
```

## Observaciones

Aspose.GIS utiliza el esquema XML del archivo GML para crear [`FeatureAttributeCollection`](../../../aspose.gis/featureattributecollection/). Los archivos de esquema XML pueden distribuirse junto con los archivos GML o pueden estar ubicados en Internet. En el primer caso, debe establecer esta opción en `true` para permitir que Aspose.GIS cargue el esquema XML.

### Ver también

* class [GmlOptions](../)
* namespace [Aspose.Gis.Formats.Gml](../../gmloptions/)
* assembly [Aspose.GIS](../../../)


