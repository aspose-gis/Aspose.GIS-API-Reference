---
title: "Klassen FeaturesSequence"
second_title: "Aspose.GIS för .NET API-referens"
description: "Aspose.Gis.FeaturesSequence-klass. FeaturesSequence representerar en uppsättning vektorobjekt."
type: docs
weight: 1660
url: /sv/net/aspose.gis/featuressequence/
---
## FeaturesSequence class

`FeaturesSequence` representerar en uppsättning vektorfunktioner.

```csharp
public abstract class FeaturesSequence : IEnumerable<Feature>
```

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| abstract [Attributes](../../aspose.gis/featuressequence/attributes/) { get; } | Hämtar samlingen av anpassade attribut för funktioner i detta [`VectorLayer`](../vectorlayer/). |
| abstract [SpatialReferenceSystem](../../aspose.gis/featuressequence/spatialreferencesystem/) { get; } | Hämtar det rumsliga referenssystemet för denna funktionssekvens. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| abstract [GetEnumerator](../../aspose.gis/featuressequence/getenumerator/)() | Returnerar en enumerator som itererar genom samlingen. |
| virtual [GetExtent](../../aspose.gis/featuressequence/getextent/)() | Hämtar ett rumsligt omfång för detta lager. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/#saveto)(AbstractPath, FileDriver) | Sparar sekvensen av objekt till lagret. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/#saveto_2)(string, FileDriver) | Sparar sekvensen av objekt till lagret. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/#saveto_1)(AbstractPath, FileDriver, SavingOptions) | Sparar sekvensen av objekt till lagret. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/#saveto_3)(string, FileDriver, SavingOptions) | Sparar sekvensen av objekt till lagret. |
| [SplitTo](../../aspose.gis/featuressequence/splitto/)() | Dela upp objekt efter geometrityp. |
| virtual [WhereEqual&lt;T&gt;](../../aspose.gis/featuressequence/whereequal/)(string, T) | Väljer objekt med attributvärde lika med det angivna värdet. |
| virtual [WhereGreater&lt;T&gt;](../../aspose.gis/featuressequence/wheregreater/)(string, T) | Väljer objekt med attributvärde större än det angivna värdet. |
| virtual [WhereGreaterOrEqual&lt;T&gt;](../../aspose.gis/featuressequence/wheregreaterorequal/)(string, T) | Väljer objekt med attributvärde större än eller lika med det angivna värdet. |
| virtual [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/#whereintersects)(Extent) | Filtrerar objekt baserat på omfattningen. |
| [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/#whereintersects_1)(FeaturesSequence) | Filtrerar objekt baserat på unionen av alla geometrier i en annan objektsekvens. |
| virtual [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/#whereintersects_2)(IGeometry) | Filtrerar objekt baserat på den angivna geometrin. |
| virtual [WhereLinq](../../aspose.gis/featuressequence/wherelinq/)(Func&lt;Feature, bool&gt;) | Kombinerar urvalskriterier till en enda fråga med linq. |
| virtual [WhereNotEqual&lt;T&gt;](../../aspose.gis/featuressequence/wherenotequal/)(string, T) | Väljer objekt med attributvärde som inte är lika med det angivna värdet. |
| virtual [WhereNotNull](../../aspose.gis/featuressequence/wherenotnull/)(string) | Väljer objekt med attribut som inte är null. |
| virtual [WhereNull](../../aspose.gis/featuressequence/wherenull/)(string) | Väljer objekt med attribut lika med null. |
| virtual [WhereSet](../../aspose.gis/featuressequence/whereset/)(string) | Väljer objekt med attribut satt. |
| virtual [WhereSmaller&lt;T&gt;](../../aspose.gis/featuressequence/wheresmaller/)(string, T) | Väljer objekt med attributvärde mindre än det angivna värdet. |
| virtual [WhereSmallerOrEqual&lt;T&gt;](../../aspose.gis/featuressequence/wheresmallerorequal/)(string, T) | Väljer objekt med attributvärde mindre än eller lika med det angivna värdet. |
| virtual [WhereUnset](../../aspose.gis/featuressequence/whereunset/)(string) | Väljer objekt där angivet attribut inte är satt. |

### Se även

* class [Feature](../feature/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


