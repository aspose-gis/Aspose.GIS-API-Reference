---
title: "GmlOptions.SchemaLocation"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Propiedad GmlOptions. Lista de pares de URI separados por espacios. El primer URI de cada par es un URI del espacio de nombres, el segundo URI es una ruta al esquema XML del espacio de nombres. Si se establece en null, GmlDriver intentará leer schemaLocation del elemento raíz del documento. El valor predeterminado es null"
type: docs
weight: 50
url: /es/net/aspose.gis.formats.gml/gmloptions/schemalocation/
---
## GmlOptions.SchemaLocation property

Lista de pares de URI separados por espacios. El primer URI de cada par es un URI del espacio de nombres, el segundo URI es una ruta al esquema XML del espacio de nombres. Si se establece en `null`, [`GmlDriver`](../../gmldriver/) intentará leer schemaLocation del elemento raíz del documento. El valor predeterminado es `null`.

```csharp
public string SchemaLocation { get; set; }
```

## Observaciones

Aspose.GIS utiliza el esquema XML del archivo GML para crear [`FeatureAttributeCollection`](../../../aspose.gis/featureattributecollection/). Por defecto, la ubicación del esquema se extrae del atributo schemaLocation. Si no existe dicho atributo o apunta a una ubicación no válida, Aspose.GIS fallará al leer el archivo GML. En este caso, establezca esta opción para que Aspose.GIS pueda cargar el esquema.

## Ejemplos

"http://site.com/namespace http://site.com/schema.xsd"

### Ver también

* class [GmlOptions](../)
* namespace [Aspose.Gis.Formats.Gml](../../gmloptions/)
* assembly [Aspose.GIS](../../../)


