---
title: "Aspose.Gis.SpatialReferencing"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "L'espace de noms Aspose.Gis.SpatialReferencing fournit des classes pour travailler avec les références spatiales et les systèmes de référence de coordonnées."
type: docs
weight: 750
url: /fr/net/aspose.gis.spatialreferencing/
---
`Aspose.Gis.SpatialReferencing` espace de noms fournit des classes pour travailler avec les références spatiales (systèmes de référence de coordonnées).

## Classes

| Classe | Description |
| --- | --- |
| [Axis](./axis/) | Un axe décrit une dimension du SRS. |
| [BursaWolfParameters](./bursawolfparameters/) | Classe contenant les paramètres de la formule Bursa‑Wolf pour transformer vers un autre datum. |
| [CompoundSpatialReferenceSystem](./compoundspatialreferencesystem/) | Un SRS composé unit deux SRS sous‑jacent, aucun d'entre eux ne pouvant être composé. |
| [Ellipsoid](./ellipsoid/) | Ellipsoid représente un ellipsoïde, qui approxime la Terre. |
| [GeocentricSpatialReferenceSystem](./geocentricspatialreferencesystem/) | Le SRS géocentrique est un SRS cartésien à 3 dimensions avec une origine au centre de la Terre. |
| [GeocentricSpatialReferenceSystemParameters](./geocentricspatialreferencesystemparameters/) | Paramètres pour créer un SRS géocentrique. Les paramètres ont des valeurs par défaut raisonnables, vous n'aurez donc à en assigner que quelques‑uns. Si vous assignez `null` à un paramètre, une valeur par défaut sera utilisée. |
| [GeographicDatum](./geographicdatum/) | Le datum géographique relie la longitude et la latitude à un lieu particulier sur la Terre. |
| [GeographicSpatialReferenceSystem](./geographicspatialreferencesystem/) | Un SRS géographique est un SRS basé sur la longitude et la latitude. Un SRS géographique peut être bidimensionnel ou tridimensionnel. Si le SRS géographique est tridimensionnel, il s'agit en fait d'un SRS composé d'un SRS bidimensionnel et d'un SRS vertical. |
| [GeographicSpatialReferenceSystemParameters](./geographicspatialreferencesystemparameters/) | Paramètres pour créer un SRS géographique. Les paramètres ont des valeurs par défaut raisonnables, vous n'aurez donc à en assigner que quelques‑uns. Si vous assignez `null` à un paramètre, une valeur par défaut sera utilisée. |
| [IdentifiableObject](./identifiableobject/) | Représente un objet pouvant avoir un code EPSG et un nom. |
| [Identifier](./identifier/) | Représente un identifiant - une référence à la description externe d'un objet. Si vous créez un SRS à partir de WKT, [`Identifier`](../aspose.gis.spatialreferencing/identifier/) correspond au mot‑clé \"AUTHORITY\". |
| [LocalDatum](./localdatum/) | Indique la méthode utilisée pour les mesures dans le système de référence spatiale local. |
| [LocalSpatialReferenceSystem](./localspatialreferencesystem/) | Le SRS local concerne les coordonnées d'un objet, pas de la Terre. |
| [PrimeMeridian](./primemeridian/) | PrimeMeridian représente un méridien où la longitude est définie à 0. |
| [ProjectedSpatialReferenceSystem](./projectedspatialreferencesystem/) | Le SRS projeté est le résultat de l'application d'une projection à un SRS géographique. Un SRS projeté peut être bidimensionnel ou tridimensionnel. Si le SRS projeté est tridimensionnel, il s'agit en fait d'un SRS composé d'un SRS projeté bidimensionnel et d'un SRS vertical unidimensionnel. |
| [ProjectedSpatialReferenceSystemParameters](./projectedspatialreferencesystemparameters/) | Paramètres pour créer un SRS projeté. Certains paramètres ont des valeurs par défaut. Certains paramètres ont des valeurs par défaut raisonnables, vous n'avez donc pas à assigner uniquement ceux‑ci. Si vous assignez `null` à ces paramètres, une valeur par défaut sera utilisée. [`ProjectionMethodName`](../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/projectionmethodname/) et [`Base`](../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/base/) n'ont pas de valeurs par défaut - vous devez assigner une valeur non `null` à ces propriétés. |
| [Projection](./projection/) | Représente une méthode de projection avec des paramètres, qui transforme (longitude, latitude) en (x, y). |
| [SpatialReferenceSystem](./spatialreferencesystem/) | Le système de référence spatiale mappe les coordonnées aux emplacements sur la Terre. Il existe différents types de SRS, voir [`Type`](../aspose.gis.spatialreferencing/spatialreferencesystem/type/). De plus, si le type de SRS est Géographique ou Projeté, le SRS peut être composé ou simple, voir [`IsCompound`](../aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/). |
| [SpatialReferenceSystemTransformation](./spatialreferencesystemtransformation/) | La transformation du système de référence spatiale transforme les géométries du système de référence spatiale source vers le système de référence spatiale cible. |
| [TransformationException](./transformationexception/) | Une exception de transformation est levée lorsqu'une erreur se produit lors de la transformation d'une coordonnée ou lors de la création de la transformation. |
| [Unit](./unit/) | Représente l'unité de mesure. |
| [VerticalDatum](./verticaldatum/) | Indique la méthode utilisée pour les mesures verticales. |
| [VerticalSpatialReferenceSystem](./verticalspatialreferencesystem/) | Le SRS vertical est un SRS unidimensionnel qui décrit les coordonnées de hauteur. |
## Énumération

| Énumération | Description |
| --- | --- |
| [AxisDirection](./axisdirection/) | La direction de l'axe définit la direction vers laquelle l'axe pointe. |
| [GeocentricAxisesOrder](./geocentricaxisesorder/) | Représente l'ordre des axes dans le SRS géocentrique. |
| [GeographicAxisesOrder](./geographicaxisesorder/) | Représente l'ordre des axes dans le SRS géographique. |
| [ParameterType](./parametertype/) | Détermine le type de paramètre dans [`Projection`](../aspose.gis.spatialreferencing/projection/). |
| [ProjectedAxisesOrder](./projectedaxisesorder/) | Représente l'ordre des axes dans le SRS géographique. |
| [SpatialReferenceSystemType](./spatialreferencesystemtype/) | Représente le type de système de référence spatiale. |


