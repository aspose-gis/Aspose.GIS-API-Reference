---
title: "Classe Identifier"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Aspose.Gis.SpatialReferencing.Identifier classe. Représente un identifiant, une référence à une description externe d'un objet. Si vous créez un SRS à partir de WKT, Identifier correspond au mot‑clé AUTHORITY."
type: docs
weight: 4610
url: /fr/net/aspose.gis.spatialreferencing/identifier/
---
## Identifier class

Représente un identifiant - une référence à une description externe d'un objet. Si vous créez un SRS à partir de WKT, `Identifier` correspond au mot‑clé "AUTHORITY".

```csharp
public class Identifier : IEquatable<Identifier>
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [Identifier](identifier/)(string, string) | Créer une nouvelle instance. |

## Propriétés

| Nom | Description |
| --- | --- |
| [AuthorityName](../../aspose.gis.spatialreferencing/identifier/authorityname/) { get; } | Un nom d'autorité, qui a fourni un [`AuthorityUniqueIdentifier`](./authorityuniqueidentifier/). |
| [AuthorityUniqueIdentifier](../../aspose.gis.spatialreferencing/identifier/authorityuniqueidentifier/) { get; } | Une façon unique de représenter un objet au sein d'un [`AuthorityName`](./authorityname/). |

## Méthodes

| Nom | Description |
| --- | --- |
| static [Epsg](../../aspose.gis.spatialreferencing/identifier/epsg/)(int) | Crée un nouvel Identifier qui représente l'identifiant EPSG avec le code *epsgCode*. |
| [Equals](../../aspose.gis.spatialreferencing/identifier/equals/#equals)(Identifier) | Indique si l'objet actuel est égal à un autre objet du même type. |
| override [Equals](../../aspose.gis.spatialreferencing/identifier/equals/#equals_1)(object) | Détermine si l'objet spécifié est égal à l'objet actuel. |
| [GetEpsgCode](../../aspose.gis.spatialreferencing/identifier/getepsgcode/)() | Si cet objet représente un identifiant EPSG valide (par ex. - le nom d'autorité est "EPSG" et l'identifiant unique d'autorité est un entier) - le retourner. Sinon - retourner -1. |
| override [GetHashCode](../../aspose.gis.spatialreferencing/identifier/gethashcode/)() | Servir de fonction de hachage par défaut. |
| [operator ==](../../aspose.gis.spatialreferencing/identifier/op_equality/) | Implémente l'opérateur ==. |
| [operator !=](../../aspose.gis.spatialreferencing/identifier/op_inequality/) | Implémente l'opérateur !=. |

## Exemples

Le système de référence spatiale WGS 84 a le code EPSG 4326, il peut donc contenir un identifiant :

```csharp
new  {  = "EPSG",  = 4326 };
```

L'ellipsoïde WGS 84 a le code EPSG 7030, et il peut contenir un identifiant :

```csharp
new  {  = "EPSG",  = 7030 };
```

### Voir aussi

* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


