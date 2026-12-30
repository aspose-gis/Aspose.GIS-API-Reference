---
title: "VectorLayer.NearestTo"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método VectorLayer. Obtiene la feature más cercana a la coordenada proporcionada."
type: docs
weight: 170
url: /es/net/aspose.gis/vectorlayer/nearestto/
---
## NearestTo(double, double) {#nearestto_1}

Obtiene la característica más cercana a la coordenada proporcionada.

```csharp
public Feature NearestTo(double x, double y)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| x | Double | X de la coordenada. |
| y | Double | Y de la coordenada. |

### Valor devuelto

La feature más cercana a la coordenada proporcionada.

### Ver también

* class [Feature](../../feature/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## NearestTo(IPoint) {#nearestto}

Obtiene la característica más cercana al punto proporcionado.

```csharp
public Feature NearestTo(IPoint point)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| punto | IPoint | El punto. |

### Valor devuelto

La feature más cercana al punto proporcionado.

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | El punto es `null`. |
| ArgumentException | El punto está vacío o no es válido. |

### Ver también

* class [Feature](../../feature/)
* interface [IPoint](../../../aspose.gis.geometries/ipoint/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


