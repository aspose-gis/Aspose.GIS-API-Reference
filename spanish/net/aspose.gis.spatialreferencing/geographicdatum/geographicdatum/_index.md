---
title: "GeographicDatum.GeographicDatum"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Constructor de GeographicDatum. Crea una nueva instancia"
type: docs
weight: 10
url: /es/net/aspose.gis.spatialreferencing/geographicdatum/geographicdatum/
---
## GeographicDatum constructor

Crea una nueva instancia.

```csharp
public GeographicDatum(string name, Ellipsoid ellipsoid, 
    BursaWolfParameters toWgs84Parameters = null, Identifier identifier = null)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| nombre | String | Nombre de este datum. |
| ellipsoid | Ellipsoid | Elipsoide de este datum. No puede ser nulo. |
| toWgs84Parameters | BursaWolfParameters | Parámetros que pueden darse a la fórmula bursa wolf, para convertir coordenadas en este datum a coordenadas en el datum WGS84. Si este datum está cerca de WGS84 y no se necesita transformación, pase los parámetros bursa wolf con todos los valores establecidos en 0. Si es nulo, ToWgs84 se establecerá a los parámetros [`IsNull`](../../bursawolfparameters/isnull/). |
| identificador | Identificador | Identificador de este datum. |

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | ellipsoid es nulo. |

### Ver también

* class [Ellipsoid](../../ellipsoid/)
* class [BursaWolfParameters](../../bursawolfparameters/)
* class [Identifier](../../identifier/)
* class [GeographicDatum](../)
* namespace [Aspose.Gis.SpatialReferencing](../../geographicdatum/)
* assembly [Aspose.GIS](../../../)


