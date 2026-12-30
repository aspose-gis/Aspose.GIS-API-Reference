---
title: "MultiStreamPath.Location"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Propiedad MultiStreamPath. Obtiene una representación en cadena de la ubicación de este AbstractPath"
type: docs
weight: 20
url: /es/net/aspose.gis/multistreampath/location/
---
## MultiStreamPath.Location property

Obtiene una representación en cadena de la ubicación de este `AbstractPath`.

```csharp
public override string Location { get; }
```

## Observaciones

Cualquier par de [`AbstractPath`](../../abstractpath/) que tengan `Location`s iguales apuntan al mismo archivo o directorio. La representación en cadena debe usar [`Separator`](../separator/) para separar los niveles de directorio.  Como ejemplo, para el sistema de archivos local una ubicación es una ruta del sistema de archivos; para blobs de Azure puede ser una ruta al blob dentro de un contenedor de blobs.

### Ver también

* class [MultiStreamPath](../)
* namespace [Aspose.Gis](../../multistreampath/)
* assembly [Aspose.GIS](../../../)


