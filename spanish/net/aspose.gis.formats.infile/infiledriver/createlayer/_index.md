---
title: "InFileDriver.CreateLayer"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método InFileDriver. Crea una capa y la abre para agregar nuevas características"
type: docs
weight: 40
url: /es/net/aspose.gis.formats.infile/infiledriver/createlayer/
---
## CreateLayer(string, InFileOptions) {#createlayer_9}

Crea una capa y la abre para añadir nuevas entidades.

```csharp
public VectorLayer CreateLayer(string path, InFileOptions options)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| ruta | String | Ruta al archivo. |
| opciones | InFileOptions | Opciones específicas del controlador. |

### Valor devuelto

Una instancia de [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Excepciones

| excepción | condición |
| --- | --- |
| InvalidOperationException | La capa ya existe. |

### Ver también

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [InFileOptions](../../infileoptions/)
* class [InFileDriver](../)
* namespace [Aspose.Gis.Formats.InFile](../../infiledriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, InFileOptions) {#createlayer_3}

Crea una capa y la abre para añadir nuevas entidades.

```csharp
public VectorLayer CreateLayer(AbstractPath path, InFileOptions options)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| ruta | AbstractPath | Ruta al archivo. |
| opciones | InFileOptions | Opciones específicas del controlador. |

### Valor devuelto

Una instancia de [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Excepciones

| excepción | condición |
| --- | --- |
| InvalidOperationException | La capa ya existe. |

### Ver también

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [InFileOptions](../../infileoptions/)
* class [InFileDriver](../)
* namespace [Aspose.Gis.Formats.InFile](../../infiledriver/)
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
* class [InFileDriver](../)
* namespace [Aspose.Gis.Formats.InFile](../../infiledriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, InFileOptions, SpatialReferenceSystem) {#createlayer_4}

Crea una capa y la abre para añadir nuevas entidades.

```csharp
public VectorLayer CreateLayer(AbstractPath path, InFileOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| ruta | AbstractPath | Ruta al archivo. |
| opciones | InFileOptions | Opciones específicas del controlador. |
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
* class [InFileOptions](../../infileoptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [InFileDriver](../)
* namespace [Aspose.Gis.Formats.InFile](../../infiledriver/)
* assembly [Aspose.GIS](../../../)


