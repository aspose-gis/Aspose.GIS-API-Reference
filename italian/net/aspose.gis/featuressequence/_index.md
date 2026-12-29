---
title: "Classe FeaturesSequence"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Classe Aspose.Gis.FeaturesSequence. FeaturesSequence rappresenta un insieme di feature vettoriali"
type: docs
weight: 1660
url: /it/net/aspose.gis/featuressequence/
---
## FeaturesSequence class

`FeaturesSequence` rappresenta un insieme di feature vettoriali.

```csharp
public abstract class FeaturesSequence : IEnumerable<Feature>
```

## Proprietà

| Nome | Descrizione |
| --- | --- |
| abstract [Attributes](../../aspose.gis/featuressequence/attributes/) { get; } | Ottiene la raccolta di attributi personalizzati per le feature in questo [`VectorLayer`](../vectorlayer/). |
| abstract [SpatialReferenceSystem](../../aspose.gis/featuressequence/spatialreferencesystem/) { get; } | Restituisce il sistema di riferimento spaziale di questa sequenza di feature. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| abstract [GetEnumerator](../../aspose.gis/featuressequence/getenumerator/)() | Restituisce un enumeratore che itera attraverso la collezione. |
| virtual [GetExtent](../../aspose.gis/featuressequence/getextent/)() | Restituisce l'estensione spaziale di questo layer. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/#saveto)(AbstractPath, FileDriver) | Salva la sequenza di feature nel layer. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/#saveto_2)(string, FileDriver) | Salva la sequenza di feature nel layer. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/#saveto_1)(AbstractPath, FileDriver, SavingOptions) | Salva la sequenza di feature nel layer. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/#saveto_3)(string, FileDriver, SavingOptions) | Salva la sequenza di feature nel layer. |
| [SplitTo](../../aspose.gis/featuressequence/splitto/)() | Dividi le feature per tipo di geometria. |
| virtual [WhereEqual&lt;T&gt;](../../aspose.gis/featuressequence/whereequal/)(string, T) | Seleziona le feature con valore dell'attributo uguale al valore fornito. |
| virtual [WhereGreater&lt;T&gt;](../../aspose.gis/featuressequence/wheregreater/)(string, T) | Seleziona le feature con valore dell'attributo maggiore del valore fornito. |
| virtual [WhereGreaterOrEqual&lt;T&gt;](../../aspose.gis/featuressequence/wheregreaterorequal/)(string, T) | Seleziona le feature con valore dell'attributo maggiore o uguale al valore fornito. |
| virtual [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/#whereintersects)(Extent) | Filtra le feature in base all'estensione. |
| [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/#whereintersects_1)(FeaturesSequence) | Filtra le feature in base all'unione di tutte le geometrie in un'altra sequenza di feature. |
| virtual [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/#whereintersects_2)(IGeometry) | Filtra le feature in base alla geometria fornita. |
| virtual [WhereLinq](../../aspose.gis/featuressequence/wherelinq/)(Func&lt;Feature, bool&gt;) | Combina i criteri di selezione in un'unica query usando linq. |
| virtual [WhereNotEqual&lt;T&gt;](../../aspose.gis/featuressequence/wherenotequal/)(string, T) | Seleziona le feature con valore dell'attributo diverso dal valore fornito. |
| virtual [WhereNotNull](../../aspose.gis/featuressequence/wherenotnull/)(string) | Seleziona le feature con attributo diverso da null. |
| virtual [WhereNull](../../aspose.gis/featuressequence/wherenull/)(string) | Seleziona le feature con attributo uguale a null. |
| virtual [WhereSet](../../aspose.gis/featuressequence/whereset/)(string) | Seleziona le feature con attributo impostato. |
| virtual [WhereSmaller&lt;T&gt;](../../aspose.gis/featuressequence/wheresmaller/)(string, T) | Seleziona le feature con valore dell'attributo inferiore al valore fornito. |
| virtual [WhereSmallerOrEqual&lt;T&gt;](../../aspose.gis/featuressequence/wheresmallerorequal/)(string, T) | Seleziona le feature con valore dell'attributo inferiore o uguale al valore fornito. |
| virtual [WhereUnset](../../aspose.gis/featuressequence/whereunset/)(string) | Seleziona le feature dove l'attributo specificato non è impostato. |

### Vedi anche

* class [Feature](../feature/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


