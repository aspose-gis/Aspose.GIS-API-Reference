---
title: "VectorLayer.UseSpatialIndex"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método VectorLayer. Carga el índice espacial para acelerar el filtrado por valores de atributos en métodos de filtro como WhereIntersects y NearestTo. Si el índice no existe, lo crea primero. Use forceRebuild para forzar la recreación del índice."
type: docs
weight: 210
url: /es/net/aspose.gis/vectorlayer/usespatialindex/
---
## UseSpatialIndex(string, bool) {#usespatialindex_1}

Carga el índice espacial para acelerar el filtrado por valores de atributos en métodos de filtro como [`WhereIntersects`](../../featuressequence/whereintersects/) y [`NearestTo`](../nearestto/). Si el índice no existe, lo crea primero. Use *forceRebuild* para forzar la recreación del índice.

```csharp
public void UseSpatialIndex(string indexPath, bool forceRebuild = false)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| indexPath | String | Ruta al archivo de índice. |
| forceRebuild | Booleano | Indica si se debe recrear el índice aunque ya exista. |

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | La ruta es `null`. |
| IOException | Ocurrió un error de E/S. |
| InvalidOperationException | El índice espacial ya está cargado para esta capa. |
| [GisException](../../gisexception/) | El archivo existe y no es un archivo de índice espacial creado por Aspose.GIS. |

### Ver también

* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## UseSpatialIndex(AbstractPath, bool) {#usespatialindex}

Carga el índice espacial para acelerar el filtrado por valores de atributos en métodos de filtro como [`WhereIntersects`](../../featuressequence/whereintersects/) y [`NearestTo`](../nearestto/). Si el índice no existe, lo crea primero. Use *forceRebuild* para forzar la recreación del índice.

```csharp
public virtual void UseSpatialIndex(AbstractPath indexPath, bool forceRebuild = false)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| indexPath | AbstractPath | Ruta al archivo de índice. |
| forceRebuild | Booleano | Indica si se debe recrear el índice aunque ya exista. |

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | La ruta es `null`. |
| IOException | Ocurrió un error de E/S. |
| InvalidOperationException | El índice espacial ya está cargado para esta capa. |
| [GisException](../../gisexception/) | El archivo existe y no es un archivo de índice espacial creado por Aspose.GIS. |

### Ver también

* class [AbstractPath](../../abstractpath/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


