---
title: "DriverOptions.ValidateGeometriesOnWrite"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Propriété DriverOptions. Détermine si les géométries doivent être validées lorsqu'elles sont ajoutées à la couche. Si la valeur est true, IsValid est appelé pour chaque géométrie lorsqu'elle est ajoutée à la couche et, si la validation échoue, IsValid est false et GisException est levée."
type: docs
weight: 90
url: /fr/net/aspose.gis/driveroptions/validategeometriesonwrite/
---
## DriverOptions.ValidateGeometriesOnWrite property

Détermine si les géométries doivent être validées lorsqu'elles sont ajoutées à la couche. Si la valeur est `true`, [`IsValid`](../../../aspose.gis.geometries/geometry/isvalid/) est appelé pour chaque géométrie lorsqu'elle est ajoutée à la couche, et si la validation échoue ([`IsValid`](../../../aspose.gis.geometries/geometry/isvalid/) est `false`), [`GisException`](../../gisexception/) est levée.

```csharp
public bool ValidateGeometriesOnWrite { get; set; }
```

## Remarques

Il s'agit d'une option de création - elle n'affecte pas l'ouverture.

### Voir aussi

* class [DriverOptions](../)
* namespace [Aspose.Gis](../../driveroptions/)
* assembly [Aspose.GIS](../../../)


