---
title: "KmlDriver.CreateLayer"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método KmlDriver. Crea una capa y la abre para agregar nuevas características"
type: docs
weight: 40
url: /es/net/aspose.gis.formats.kml/kmldriver/createlayer/
---
## CreateLayer(string, KmlOptions) {#createlayer_9}

Crea una capa y la abre para añadir nuevas entidades.

```csharp
public VectorLayer CreateLayer(string path, KmlOptions options)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| ruta | String | Ruta al archivo. |
| opciones | KmlOptions | Opciones específicas del controlador. |

### Valor devuelto

Una instancia de [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Excepciones

| excepción | condición |
| --- | --- |
| InvalidOperationException | La capa ya existe. |

### Ver también

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [KmlOptions](../../kmloptions/)
* class [KmlDriver](../)
* namespace [Aspose.Gis.Formats.Kml](../../kmldriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, KmlOptions) {#createlayer_3}

Crea una capa y la abre para añadir nuevas entidades.

```csharp
public VectorLayer CreateLayer(AbstractPath path, KmlOptions options)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| ruta | AbstractPath | Ruta al archivo. |
| opciones | KmlOptions | Opciones específicas del controlador. |

### Valor devuelto

Una instancia de [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Excepciones

| excepción | condición |
| --- | --- |
| InvalidOperationException | La capa ya existe. |

### Ver también

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [KmlOptions](../../kmloptions/)
* class [KmlDriver](../)
* namespace [Aspose.Gis.Formats.Kml](../../kmldriver/)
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
* class [KmlDriver](../)
* namespace [Aspose.Gis.Formats.Kml](../../kmldriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, KmlOptions, SpatialReferenceSystem) {#createlayer_4}

Crea una capa y la abre para añadir nuevas entidades.

```csharp
public VectorLayer CreateLayer(AbstractPath path, KmlOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| ruta | AbstractPath | Ruta al archivo. |
| opciones | KmlOptions | Opciones específicas del controlador. |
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
* class [KmlOptions](../../kmloptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [KmlDriver](../)
* namespace [Aspose.Gis.Formats.Kml](../../kmldriver/)
* assembly [Aspose.GIS](../../../)


