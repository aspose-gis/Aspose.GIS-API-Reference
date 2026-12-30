---
title: "Clase AbstractPath"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Clase Aspose.Gis.AbstractPath. Un AbstractPath es una clase base para clases que especifican una ubicación única en un entorno similar a un sistema de archivos, como un sistema de archivos local, un almacenamiento de archivos remoto o un archivo ZIP, entre otros."
type: docs
weight: 10
url: /es/net/aspose.gis/abstractpath/
---
## AbstractPath class

Un `AbstractPath` es una clase base para clases que especifican una ubicación única en un entorno similar a un sistema de archivos, como un sistema de archivos local, un almacenamiento de archivos remoto o un archivo ZIP, entre otros.

```csharp
public abstract class AbstractPath
```

## Propiedades

| Nombre | Descripción |
| --- | --- |
| abstract [Location](../../aspose.gis/abstractpath/location/) { get; } | Obtiene una representación en cadena de la ubicación de este `AbstractPath`. |
| abstract [Separator](../../aspose.gis/abstractpath/separator/) { get; } | Obtiene un carácter separador usado para separar los niveles de directorio de la cadena [`Location`](./location/). |

## Métodos

| Nombre | Descripción |
| --- | --- |
| static [FromLocalPath](../../aspose.gis/abstractpath/fromlocalpath/)(string) | Crea un `AbstractPath` que representa una ubicación en el sistema de archivos local. |
| static [FromStream](../../aspose.gis/abstractpath/fromstream/)(Stream) | Crea un `AbstractPath` a partir de un Stream. |
| virtual [Combine](../../aspose.gis/abstractpath/combine/)(string) | Combina este `AbstractPath` con los componentes de ruta especificados. |
| abstract [Delete](../../aspose.gis/abstractpath/delete/)() | Elimina un archivo apuntado por esta ruta. |
| [GetExtension](../../aspose.gis/abstractpath/getextension/)() | Devuelve la extensión de este `AbstractPath`. |
| [GetFileName](../../aspose.gis/abstractpath/getfilename/)() | Devuelve el nombre de archivo y la extensión de este `AbstractPath`. |
| [GetFileNameWithoutExtension](../../aspose.gis/abstractpath/getfilenamewithoutextension/)() | Devuelve el nombre de archivo de este `AbstractPath` sin la extensión. |
| abstract [IsFile](../../aspose.gis/abstractpath/isfile/)() | Obtiene un valor que indica si esta ruta apunta a un archivo existente que puede abrirse para lectura. |
| abstract [ListDirectory](../../aspose.gis/abstractpath/listdirectory/)() | Devuelve rutas ubicadas dentro de este `AbstractPath`, si es un directorio. |
| abstract [Open](../../aspose.gis/abstractpath/open/)(FileAccess) | Abre este `AbstractPath` como un archivo. |
| virtual [WithExtension](../../aspose.gis/abstractpath/withextension/)(string) | Devuelve un nuevo `AbstractPath` con la extensión de archivo cambiada al valor especificado. |

## Observaciones

Un `AbstractPath` puede especificar una ubicación en un sistema de archivos local, una ubicación en un sistema de archivos remoto o un almacenamiento externo como Azure Blob Storage, entre otros. La ubicación puede apuntar a objetos similares a archivos existentes o no existentes, objetos similares a directorios, o tener cualquier otro significado razonable para el entorno al que pertenece. Por ejemplo, un heredero de `AbstractPath` que representa una ubicación en el sistema de archivos local puede apuntar a un archivo existente, a un directorio, o a un lugar en el sistema de archivos que aún no ha sido creado. Para poner a disposición de `Aspose.GIS` un nuevo almacenamiento tipo sistema de archivos, se debe heredar esta clase e implementar sus métodos abstractos.

### Ver también

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


