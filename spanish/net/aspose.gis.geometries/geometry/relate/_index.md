---
title: "Geometry.Relate"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método Geometry. Determina si la matriz de intersección DE9IM de esta geometría y una geometría especificada coincide con el patrón proporcionado"
type: docs
weight: 300
url: /es/net/aspose.gis.geometries/geometry/relate/
---
## Geometry.Relate method

Determina si la matriz de intersección DE-9IM de esta geometría y una geometría especificada coincide con el patrón proporcionado.

```csharp
public bool Relate(IGeometry other, string intersectionPatternMatrix)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| otro | IGeometry | Una geometría. |
| intersectionPatternMatrix | String | Un patrón con el que coincidir. Debe ser una cadena de longitud igual a 9. Cada carácter de la cadena representa la dimensión esperada de una intersección: carácter 0 - entre los interiores de las geometrías. carácter 1 - entre el interior de esta geometría y el límite de otra geometría. carácter 2 - entre el interior de esta geometría y el exterior de otra geometría. carácter 3 - entre el límite de esta geometría y el interior de otra geometría. carácter 4 - entre los límites de las geometrías. carácter 5 - entre el límite de esta geometría y el exterior de otra geometría. carácter 6 - entre el exterior de esta geometría y el interior de otra geometría. carácter 7 - entre el exterior de esta geometría y el límite de otra geometría. carácter 8 - entre los exteriores de las geometrías. Los valores posibles de cada carácter son: * - cualquier valor;F - sin intersección;T - cualquier intersección;0 - intersección de punto (p. ej., punto compartido);1 - intersección de línea (p. ej., segmento de línea compartido);2 - intersección de área (p. ej., parte compartida de polígono); Por ejemplo, un patrón de intersección "F0*******" indica que no debe haber intersección entre los interiores de las geometrías y que la intersección entre los límites de las geometrías debe ser un punto. Consulte la especificación OpenGIS Simple Features para más detalles sobre el patrón de la matriz de intersección. |

### Valor devuelto

`true` si esta matriz de intersección coincide con el patrón; `false` de lo contrario.

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | *other* es null. |
| ArgumentException | Una de las geometrías es inválida de tal manera que la operación no puede completarse. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) de las geometrías no son equivalentes. Puede usar [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) para convertir las geometrías al mismo sistema de referencia espacial. |

## Observaciones

Este método construye la matriz de intersección DE-9IM y la compara con el patrón. Consulte la especificación OpenGIS Simple Features para obtener más detalles sobre la matriz de intersección DE-9IM.

## Ejemplos

El siguiente código:

```csharp
geometry.Relate(other, "T*F**FFF*");
```

detectará si las geometrías son espacialmente iguales.

### Ver también

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


