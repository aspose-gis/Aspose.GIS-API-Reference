---
title: "Classe GeocentricSpatialReferenceSystemParameters"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Aspose.Gis.SpatialReferencing.GeocentricSpatialReferenceSystemParameters classe. Paramètres pour créer un SRS géocentrique. Les paramètres ont des valeurs par défaut raisonnables, vous n’aurez donc à en assigner que certains. Si vous affectez null à un paramètre, une valeur par défaut sera utilisée."
type: docs
weight: 4550
url: /fr/net/aspose.gis.spatialreferencing/geocentricspatialreferencesystemparameters/
---
## GeocentricSpatialReferenceSystemParameters class

Paramètres pour créer un SRS géocentrique. Les paramètres ont des valeurs par défaut raisonnables, vous n'aurez donc à en assigner que quelques‑uns. Si vous assignez `null` à un paramètre, une valeur par défaut sera utilisée.

```csharp
public class GeocentricSpatialReferenceSystemParameters
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [GeocentricSpatialReferenceSystemParameters](geocentricspatialreferencesystemparameters/)() | Le constructeur par défaut. |

## Propriétés

| Nom | Description |
| --- | --- |
| [AxisesOrder](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystemparameters/axisesorder/) { get; set; } | Ordre des axes. Par défaut XYZ. |
| [Datum](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystemparameters/datum/) { get; set; } | Datum du SRS géocentrique. La valeur par défaut est [`Wgs84`](../geographicdatum/wgs84/). |
| [LinearUnit](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystemparameters/linearunit/) { get; set; } | Unités à utiliser dans ce SRS. Par défaut [`Meter`](../unit/meter/). |
| [Name](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystemparameters/name/) { get; set; } | Nom du SRS géocentrique. La valeur par défaut est "Unnamed". |
| [PrimeMeridian](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystemparameters/primemeridian/) { get; set; } | Premier méridien de ce SRS. Par défaut [`Greenwich`](../primemeridian/greenwich/). |
| [XAxis](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystemparameters/xaxis/) { get; set; } | Axe du SRS géocentrique qui décrit la dimension 'X' (axe qui pointe vers le premier méridien). |
| [YAxis](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystemparameters/yaxis/) { get; set; } | Axe du SRS géocentrique qui décrit la dimension 'Y' (axe qui pointe à gauche ou à droite de l'axe X sur le plan équatorial). Par défaut, axe orienté vers l'est. |
| [ZAxis](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystemparameters/zaxis/) { get; set; } | Axe du SRS géocentrique qui décrit la dimension 'Z' (axe qui pointe vers le pôle nord ou sud). Par défaut, axe orienté vers le nord. |

### Voir aussi

* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


