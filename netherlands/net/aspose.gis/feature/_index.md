---
title: "Klasse Feature"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Aspose.Gis.Feature klasse. Een geografisch kenmerk samengesteld uit een geometrie en door de gebruiker gedefinieerde attributen"
type: docs
weight: 1620
url: /nl/net/aspose.gis/feature/
---
## Feature class

Een geografisch object samengesteld uit een geometrie en door de gebruiker gedefinieerde attributen.

```csharp
public class Feature
```

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [Geometry](../../aspose.gis/feature/geometry/) { get; set; } | Haalt de geometrie van het kenmerk op of stelt deze in. Mag niet `null` zijn, gebruik [`Null`](../../aspose.gis.geometries/geometry/null/) om ontbrekende geometrie aan te geven. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| [CopyValues](../../aspose.gis/feature/copyvalues/)(Feature) | Kopieert waarden van attributen van een ander kenmerk. |
| [GetValue](../../aspose.gis/feature/getvalue/#getvalue)(string) | Haalt de waarde van een attribuut op. |
| [GetValue&lt;T&gt;](../../aspose.gis/feature/getvalue/#getvalue_1)(string) | Haalt de waarde van een attribuut op. |
| [GetValueOrDefault](../../aspose.gis/feature/getvalueordefault/#getvalueordefault)(string, object) | Haalt de waarde van een attribuut op, of [`DefaultValue`](../featureattribute/defaultvalue/) als de waarde niet is ingesteld of `null` is. |
| [GetValueOrDefault&lt;T&gt;](../../aspose.gis/feature/getvalueordefault/#getvalueordefault_1)(string) | Haalt de waarde van een attribuut op, of [`DefaultValue`](../featureattribute/defaultvalue/) als de waarde niet is ingesteld of `null` is. |
| [GetValueOrDefault&lt;T&gt;](../../aspose.gis/feature/getvalueordefault/#getvalueordefault_2)(string, object) | Haalt de waarde van een attribuut op, of [`DefaultValue`](../featureattribute/defaultvalue/) als de waarde niet is ingesteld of `null` is. |
| [GetValues](../../aspose.gis/feature/getvalues/)(object[], object) | Retourneert de waarden voor alle attributen in een array. |
| [GetValuesDump](../../aspose.gis/feature/getvaluesdump/)(object) | Retourneert de waarden voor alle attributen in een array. Overweeg om de [`GetValues`](./getvalues/) methode te gebruiken om extra geheugenallocatie te vermijden. |
| [GetValuesList&lt;T&gt;](../../aspose.gis/feature/getvalueslist/)(string, string, int) | Haalt de waarden van een attribuutreeks op als een lijst. |
| [IsValueNull](../../aspose.gis/feature/isvaluenull/)(string) | Bepaalt of het opgegeven attribuut expliciet is ingesteld op `null`. |
| [IsValueSet](../../aspose.gis/feature/isvalueset/)(string) | Controleert of de attribuutwaarde is ingesteld in dit kenmerk. |
| [SetValue&lt;T&gt;](../../aspose.gis/feature/setvalue/)(string, T) | Stelt een nieuwe waarde van een attribuut in. |
| [SetValueNull](../../aspose.gis/feature/setvaluenull/)(string) | Stelt de waarde van het attribuut in op `null`. |
| [SetValues](../../aspose.gis/feature/setvalues/)(object[]) | Stelt nieuwe waarden in voor alle attributen. Overweeg ook om de [`CopyValues`](./copyvalues/) methode te gebruiken om het instellen van waarden in één oproep te stroomlijnen. |
| [UnsetValue](../../aspose.gis/feature/unsetvalue/)(string) | Verwijdert de attribuutwaarde uit dit kenmerk. |

### Zie ook

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


