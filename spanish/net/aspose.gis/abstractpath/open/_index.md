---
title: "AbstractPath.Open"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método AbstractPath. Abre este AbstractPath como un archivo"
type: docs
weight: 120
url: /es/net/aspose.gis/abstractpath/open/
---
## AbstractPath.Open method

Abre este `AbstractPath` como un archivo.

```csharp
public abstract Stream Open(FileAccess access)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| acceso | FileAccess | Especifica un subconjunto de operaciones que pueden realizarse en un Stream. |

### Valor devuelto

Un Stream abierto con el FileAccess especificado.

## Observaciones

Si *access* tiene la bandera Write activada y el archivo no existe, un heredero debe crearlo.  Un `AbstractPath` puede abrirse múltiples veces por `Aspose.GIS`. Esto es necesario para leer un archivo de forma independiente con múltiples streams. No debe almacenar en caché el resultado, sino devolver un nuevo Stream cada vez que se llama a este método.

### Ver también

* class [AbstractPath](../)
* namespace [Aspose.Gis](../../abstractpath/)
* assembly [Aspose.GIS](../../../)


