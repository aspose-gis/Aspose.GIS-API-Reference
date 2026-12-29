---
title: "FileGdbOptions.EnsureValidCoordinatesRange"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Propriété FileGdbOptions. Indique si les coordonnées doivent être dans une plage valide"
type: docs
weight: 30
url: /fr/net/aspose.gis.formats.filegdb/filegdboptions/ensurevalidcoordinatesrange/
---
## FileGdbOptions.EnsureValidCoordinatesRange property

Indique si les coordonnées doivent être dans la plage valide.

```csharp
public bool EnsureValidCoordinatesRange { get; set; }
```

## Remarques

Il s'agit d'une option de création et elle n'affecte pas la lecture et la modification. Si elle est définie sur `true`, une exception sera levée lors de la tentative d'écrire une coordonnée avec des valeurs hors de la plage valide. Si elle est définie sur `false`, cette coordonnée sera écrite silencieusement. La plage valide est définie par [`CoordinatePrecisionGrid`](../coordinateprecisiongrid/). Consultez la documentation de [`CoordinatePrecisionGrid`](../coordinateprecisiongrid/) pour savoir comment la plage valide est déterminée à partir de la grille de précision de coordonnées. La valeur par défaut est `false`.

### Voir aussi

* class [FileGdbOptions](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdboptions/)
* assembly [Aspose.GIS](../../../)


