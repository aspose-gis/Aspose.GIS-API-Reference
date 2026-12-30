---
title: "MapInfoTabDriver.CreateLayer"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método MapInfoTabDriver. Crea una capa y la abre para agregar nuevas entidades"
type: docs
weight: 40
url: /es/net/aspose.gis.formats.mapinfotab/mapinfotabdriver/createlayer/
---
## CreateLayer(string, MapInfoTabOptions) {#createlayer_9}

Crea una capa y la abre para añadir nuevas entidades.

```csharp
public VectorLayer CreateLayer(string path, MapInfoTabOptions options)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| ruta | String | Ruta al archivo. |
| opciones | MapInfoTabOptions | Opciones específicas del controlador. |

### Valor devuelto

Una instancia de [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Excepciones

| excepción | condición |
| --- | --- |
| InvalidOperationException | La capa ya existe. |

### Ver también

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [MapInfoTabOptions](../../mapinfotaboptions/)
* class [MapInfoTabDriver](../)
* namespace [Aspose.Gis.Formats.MapInfoTab](../../mapinfotabdriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, MapInfoTabOptions) {#createlayer_3}

Crea una capa y la abre para añadir nuevas entidades.

```csharp
public VectorLayer CreateLayer(AbstractPath path, MapInfoTabOptions options)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| ruta | AbstractPath | Ruta al archivo. |
| opciones | MapInfoTabOptions | Opciones específicas del controlador. |

### Valor devuelto

Una instancia de [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Excepciones

| excepción | condición |
| --- | --- |
| InvalidOperationException | La capa ya existe. |

### Ver también

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [MapInfoTabOptions](../../mapinfotaboptions/)
* class [MapInfoTabDriver](../)
* namespace [Aspose.Gis.Formats.MapInfoTab](../../mapinfotabdriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, DriverOptions, SpatialReferenceSystem) {#createlayer_2}

Crea una capa y la abre para añadir nuevas entidades.

```csharp
public override VectorLayer CreateLayer(AbstractPath path, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| ruta | AbstractPath | Ruta al archivo. |
| opciones | DriverOptions | Opciones específicas del controlador. |
| spatialReferenceSystem | SpatialReferenceSystem | Sistema de referencia espacial. |

### Valor devuelto

Una instancia de [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Excepciones

| excepción | condición |
| --- | --- |
| InvalidOperationException | La capa ya existe. |

### Ver también

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [DriverOptions](../../../aspose.gis/driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [MapInfoTabDriver](../)
* namespace [Aspose.Gis.Formats.MapInfoTab](../../mapinfotabdriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, MapInfoTabOptions, SpatialReferenceSystem) {#createlayer_4}

Crea una capa y la abre para añadir nuevas entidades.

```csharp
public VectorLayer CreateLayer(AbstractPath path, MapInfoTabOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| ruta | AbstractPath | Ruta al archivo. |
| opciones | MapInfoTabOptions | Opciones específicas del controlador. |
| spatialReferenceSystem | SpatialReferenceSystem | Sistema de referencia espacial. |

### Valor devuelto

Una instancia de [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Excepciones

| excepción | condición |
| --- | --- |
| InvalidOperationException | La capa ya existe. |
| NotSupportedException | El sistema de referencia espacial no es compatible con el controlador. |

### Ver también

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [MapInfoTabOptions](../../mapinfotaboptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [MapInfoTabDriver](../)
* namespace [Aspose.Gis.Formats.MapInfoTab](../../mapinfotabdriver/)
* assembly [Aspose.GIS](../../../)


