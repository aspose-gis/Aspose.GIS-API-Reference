---
title: "Clase MultiStreamPath"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Clase Aspose.Gis.MultiStreamPath. Esta clase trabaja con formatos que contienen varios archivos."
type: docs
weight: 3430
url: /es/net/aspose.gis/multistreampath/
---
## MultiStreamPath class

Esta clase trabaja con formatos que contienen varios archivos.

```csharp
public class MultiStreamPath : AbstractPath, IDisposable
```

## Constructores

| Nombre | Descripción |
| --- | --- |
| [MultiStreamPath](multistreampath/)(string, Dictionary&lt;string, Stream&gt;) | Cree una instancia de `MultiStreamPath`. |

## Propiedades

| Nombre | Descripción |
| --- | --- |
| override [Location](../../aspose.gis/multistreampath/location/) { get; } | Obtiene una representación en cadena de la ubicación de este `AbstractPath`. |
| override [Separator](../../aspose.gis/multistreampath/separator/) { get; } | Obtiene un carácter separador usado para separar los niveles de directorio de la cadena [`Location`](./location/). |
| [StreamSet](../../aspose.gis/multistreampath/streamset/) { get; } | Un conjunto de flujos reales que están mapeados a nombres de archivo. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| virtual [Combine](../../aspose.gis/abstractpath/combine/)(string) | Combina este [`AbstractPath`](../abstractpath/) con los componentes de ruta especificados. |
| override [Delete](../../aspose.gis/multistreampath/delete/)() | Elimina un archivo apuntado por esta ruta. |
| [Dispose](../../aspose.gis/multistreampath/dispose/)() | Destruye el objeto y su contenido. |
| [GetExtension](../../aspose.gis/abstractpath/getextension/)() | Devuelve la extensión de este [`AbstractPath`](../abstractpath/). |
| [GetFileName](../../aspose.gis/abstractpath/getfilename/)() | Devuelve el nombre de archivo y la extensión de este [`AbstractPath`](../abstractpath/). |
| [GetFileNameWithoutExtension](../../aspose.gis/abstractpath/getfilenamewithoutextension/)() | Devuelve el nombre de archivo de este [`AbstractPath`](../abstractpath/) sin la extensión. |
| override [IsFile](../../aspose.gis/multistreampath/isfile/)() | Obtiene un valor que indica si esta ruta apunta a un archivo existente que puede abrirse para lectura. |
| override [ListDirectory](../../aspose.gis/multistreampath/listdirectory/)() | Devuelve rutas ubicadas dentro de este `AbstractPath`, si es un directorio. |
| override [Open](../../aspose.gis/multistreampath/open/)(FileAccess) | Abstrae un conjunto de formatos de archivos múltiples de transmisión abierta como una ruta para acceder a datos. |
| virtual [WithExtension](../../aspose.gis/abstractpath/withextension/)(string) | Devuelve un nuevo [`AbstractPath`](../abstractpath/) con la extensión de archivo cambiada al valor especificado. |

### Ver también

* class [AbstractPath](../abstractpath/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


