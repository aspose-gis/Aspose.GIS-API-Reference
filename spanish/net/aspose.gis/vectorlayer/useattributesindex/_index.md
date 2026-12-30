---
title: "VectorLayer.UseAttributesIndex"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método VectorLayer. Carga el índice de atributos para acelerar el filtrado por valor de atributos en métodos de filtro como WhereGreater. Si el índice no existe, lo crea primero. Usa forceRebuild para forzar la recreación del índice."
type: docs
weight: 200
url: /es/net/aspose.gis/vectorlayer/useattributesindex/
---
## UseAttributesIndex(string, string, bool) {#useattributesindex_1}

Carga el índice de atributos para acelerar el filtrado por valores de atributos en métodos de filtro como [`WhereGreater`](../../featuressequence/wheregreater/). Si el índice no existe, lo crea primero. Use *forceRebuild* para forzar la recreación del índice.

```csharp
public void UseAttributesIndex(string indexPath, string attributeName, bool forceRebuild = false)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| indexPath | String | Ruta al archivo de índice. |
| attributeName | String | Nombre del atributo sobre el que crear el índice. |
| forceRebuild | Booleano | Indica si se debe recrear el índice aunque ya exista. |

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | El argumento es `null`. |
| ArgumentException | No existe ningún atributo con ese nombre en la capa. |
| IOException | Ocurrió un error de E/S. |
| InvalidOperationException | El índice para el atributo especificado ya está cargado en esta capa. |
| [GisException](../../gisexception/) | El archivo existe y no es un archivo de índice de atributos creado por Aspose.GIS. |

### Ver también

* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## UseAttributesIndex(AbstractPath, string, bool) {#useattributesindex}

Carga el índice de atributos para acelerar el filtrado por valores de atributos en métodos de filtro como [`WhereGreater`](../../featuressequence/wheregreater/). Si el índice no existe, lo crea primero. Use *forceRebuild* para forzar la recreación del índice.

```csharp
public virtual void UseAttributesIndex(AbstractPath indexPath, string attributeName, 
    bool forceRebuild = false)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| indexPath | AbstractPath | Ruta al archivo de índice. |
| attributeName | String | Nombre del atributo sobre el que crear el índice. |
| forceRebuild | Booleano | Indica si se debe recrear el índice aunque ya exista. |

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | El argumento es `null`. |
| ArgumentException | No existe ningún atributo con ese nombre en la capa. |
| IOException | Ocurrió un error de E/S. |
| InvalidOperationException | El índice para el atributo especificado ya está cargado en esta capa. |
| [GisException](../../gisexception/) | El archivo existe y no es un archivo de índice de atributos creado por Aspose.GIS. |

### Ver también

* class [AbstractPath](../../abstractpath/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


