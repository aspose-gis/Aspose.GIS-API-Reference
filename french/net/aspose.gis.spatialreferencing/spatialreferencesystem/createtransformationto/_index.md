---
title: "SpatialReferenceSystem.CreateTransformationTo"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode SpatialReferenceSystem. Crée une transformation de ce SpatialReferenceSystem vers un autre SpatialReferenceSystem"
type: docs
weight: 180
url: /fr/net/aspose.gis.spatialreferencing/spatialreferencesystem/createtransformationto/
---
## SpatialReferenceSystem.CreateTransformationTo method

Crée une transformation de ce `SpatialReferenceSystem` vers un autre `SpatialReferenceSystem`.

```csharp
public SpatialReferenceSystemTransformation CreateTransformationTo(SpatialReferenceSystem targetSrs)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| targetSrs | SpatialReferenceSystem | Un autre `SpatialReferenceSystem`. |

### Valeur de retour

Transformation de ce `SpatialReferenceSystem` vers un autre `SpatialReferenceSystem`.

### Exceptions

| exception | condition |
| --- | --- |
| NotSupportedException | La transformation entre ce `SpatialReferenceSystem` et l'argument n'est pas prise en charge. Cela peut se produire parce qu'une des projections n'est pas supportée, ou qu'un des systèmes est [`VerticalSpatialReferenceSystem`](../../verticalspatialreferencesystem/) ou [`LocalSpatialReferenceSystem`](../../localspatialreferencesystem/). |
| [TransformationException](../../transformationexception/) | La création de la transformation a échoué en raison de paramètres incorrects dans le `SpatialReferenceSystem`. |

### Voir aussi

* method [TryCreateTransformationTo](../trycreatetransformationto/)
* class [SpatialReferenceSystemTransformation](../../spatialreferencesystemtransformation/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


