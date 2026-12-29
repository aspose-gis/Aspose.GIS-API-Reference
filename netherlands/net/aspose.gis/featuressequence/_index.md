---
title: "Klasse FeaturesSequence"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Aspose.Gis.FeaturesSequence klasse. FeaturesSequence vertegenwoordigt een verzameling vectorfeatures"
type: docs
weight: 1660
url: /nl/net/aspose.gis/featuressequence/
---
## FeaturesSequence class

`FeaturesSequence` vertegenwoordigt een set vectorfeatures.

```csharp
public abstract class FeaturesSequence : IEnumerable<Feature>
```

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| abstract [Attributes](../../aspose.gis/featuressequence/attributes/) { get; } | Haalt de collectie van aangepaste attributen op voor features in deze [`VectorLayer`](../vectorlayer/). |
| abstract [SpatialReferenceSystem](../../aspose.gis/featuressequence/spatialreferencesystem/) { get; } | Haalt het ruimtelijk referentiesysteem op van deze objectenreeks. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| abstract [GetEnumerator](../../aspose.gis/featuressequence/getenumerator/)() | Retourneert een enumerator die door de collectie iterereert. |
| virtual [GetExtent](../../aspose.gis/featuressequence/getextent/)() | Haalt een ruimtelijke omvang van deze laag op. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/#saveto)(AbstractPath, FileDriver) | Slaat de features-reeks op in de laag. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/#saveto_2)(string, FileDriver) | Slaat de features-reeks op in de laag. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/#saveto_1)(AbstractPath, FileDriver, SavingOptions) | Slaat de features-reeks op in de laag. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/#saveto_3)(string, FileDriver, SavingOptions) | Slaat de features-reeks op in de laag. |
| [SplitTo](../../aspose.gis/featuressequence/splitto/)() | Splits features op geometrie-type. |
| virtual [WhereEqual&lt;T&gt;](../../aspose.gis/featuressequence/whereequal/)(string, T) | Selecteert features met attribuutwaarde gelijk aan de opgegeven waarde. |
| virtual [WhereGreater&lt;T&gt;](../../aspose.gis/featuressequence/wheregreater/)(string, T) | Selecteert features met attribuutwaarde groter dan de opgegeven waarde. |
| virtual [WhereGreaterOrEqual&lt;T&gt;](../../aspose.gis/featuressequence/wheregreaterorequal/)(string, T) | Selecteert features met attribuutwaarde groter dan of gelijk aan de opgegeven waarde. |
| virtual [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/#whereintersects)(Extent) | Filtert features op basis van de extent. |
| [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/#whereintersects_1)(FeaturesSequence) | Filtert features op basis van de unie van alle geometrieën in een andere features-reeks. |
| virtual [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/#whereintersects_2)(IGeometry) | Filtert features op basis van de opgegeven geometrie. |
| virtual [WhereLinq](../../aspose.gis/featuressequence/wherelinq/)(Func&lt;Feature, bool&gt;) | Combineert selectiecriteria tot één query met behulp van linq. |
| virtual [WhereNotEqual&lt;T&gt;](../../aspose.gis/featuressequence/wherenotequal/)(string, T) | Selecteert features met attribuutwaarde die niet gelijk is aan de opgegeven waarde. |
| virtual [WhereNotNull](../../aspose.gis/featuressequence/wherenotnull/)(string) | Selecteert features met attribuut dat niet gelijk is aan null. |
| virtual [WhereNull](../../aspose.gis/featuressequence/wherenull/)(string) | Selecteert features met attribuut gelijk aan null. |
| virtual [WhereSet](../../aspose.gis/featuressequence/whereset/)(string) | Selecteert features met een ingesteld attribuut. |
| virtual [WhereSmaller&lt;T&gt;](../../aspose.gis/featuressequence/wheresmaller/)(string, T) | Selecteert features met attribuutwaarde kleiner dan de opgegeven waarde. |
| virtual [WhereSmallerOrEqual&lt;T&gt;](../../aspose.gis/featuressequence/wheresmallerorequal/)(string, T) | Selecteert features met attribuutwaarde kleiner dan of gelijk aan de opgegeven waarde. |
| virtual [WhereUnset](../../aspose.gis/featuressequence/whereunset/)(string) | Selecteert features waarbij het opgegeven attribuut niet is ingesteld. |

### Zie ook

* class [Feature](../feature/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


