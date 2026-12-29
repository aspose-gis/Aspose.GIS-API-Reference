---
title: "Classe VectorLayer"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Classe Aspose.Gis.VectorLayer. Rappresenta un layer vettoriale. Un layer vettoriale è una raccolta di feature geografiche memorizzate in un file"
type: docs
weight: 5050
url: /it/net/aspose.gis/vectorlayer/
---
## VectorLayer class

Rappresenta un layer vettoriale. Un layer vettoriale è una collezione di feature geografiche, memorizzata in un file.

```csharp
public abstract class VectorLayer : FeaturesSequence, IDisposable
```

## Proprietà

| Nome | Descrizione |
| --- | --- |
| override [Attributes](../../aspose.gis/vectorlayer/attributes/) { get; } | Restituisce la raccolta di attributi personalizzati per le feature in questo `VectorLayer`. |
| virtual [Count](../../aspose.gis/vectorlayer/count/) { get; } | Restituisce il numero di feature in questo layer. |
| abstract [Driver](../../aspose.gis/vectorlayer/driver/) { get; } | Restituisce il [`Driver`](./driver/) che ha istanziato questo layer. |
| abstract [GeometryType](../../aspose.gis/vectorlayer/geometrytype/) { get; } | Restituisce il tipo di geometria per il layer. |
| virtual [Item](../../aspose.gis/vectorlayer/item/) { get; } | Restituisce il [`Feature`](../feature/) all'indice specificato. |
| abstract [SpatialReferenceSystem](../../aspose.gis/featuressequence/spatialreferencesystem/) { get; } | Restituisce il sistema di riferimento spaziale di questa sequenza di feature. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| static [Create](../../aspose.gis/vectorlayer/create/#create)(AbstractPath, FileDriver) | Crea il layer e lo apre per aggiungere nuove feature. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_4)(string, FileDriver) | Crea il layer e lo apre per aggiungere nuove feature. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_1)(AbstractPath, FileDriver, DriverOptions) | Crea il layer e lo apre per aggiungere nuove feature. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_3)(AbstractPath, FileDriver, SpatialReferenceSystem) | Crea il layer e lo apre per l'aggiunta. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_5)(string, FileDriver, DriverOptions) | Crea il layer e lo apre per aggiungere nuove feature. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_7)(string, FileDriver, SpatialReferenceSystem) | Crea il layer e lo apre per l'aggiunta. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_2)(AbstractPath, FileDriver, DriverOptions, SpatialReferenceSystem) | Crea il layer e lo apre per l'aggiunta. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_6)(string, FileDriver, DriverOptions, SpatialReferenceSystem) | Crea il layer e lo apre per l'aggiunta. |
| static [Open](../../aspose.gis/vectorlayer/open/#open)(AbstractPath, FileDriver) | Apri il layer in lettura. |
| static [Open](../../aspose.gis/vectorlayer/open/#open_2)(string, FileDriver) | Apri il layer in lettura. |
| static [Open](../../aspose.gis/vectorlayer/open/#open_1)(AbstractPath, FileDriver, DriverOptions) | Apri il layer in lettura. |
| static [Open](../../aspose.gis/vectorlayer/open/#open_3)(string, FileDriver, DriverOptions) | Apri il layer in lettura. |
| virtual [Add](../../aspose.gis/vectorlayer/add/#add)(Feature) | Aggiunge una nuova feature al layer, se supportata dal [`Driver`](./driver/) del `VectorLayer`. |
| virtual [Add](../../aspose.gis/vectorlayer/add/#add_1)(Feature, IFeatureStyle) | Aggiunge una nuova feature con lo stile specificato al layer, se supportata dal [`Driver`](./driver/) del `VectorLayer`. |
| [AsInMemory](../../aspose.gis/vectorlayer/asinmemory/)() | Crea un clone di layer nel formato InMemory. |
| [ConstructFeature](../../aspose.gis/vectorlayer/constructfeature/)() | Crea (ma non aggiunge al layer) una nuova feature con attributi corrispondenti alla raccolta di attributi di questo layer. Quando hai finito di impostare i dati per la feature, usa [`Add`](./add/) per aggiungere la feature al layer. |
| [CopyAttributes](../../aspose.gis/vectorlayer/copyattributes/#copyattributes)(FeaturesSequence) | Copia gli attributi di altri `VectorLayer` in questo. |
| [CopyAttributes](../../aspose.gis/vectorlayer/copyattributes/#copyattributes_1)(FeaturesSequence, IAttributesConverter) | Copia gli attributi di altri `VectorLayer` in questo. |
| [Dispose](../../aspose.gis/vectorlayer/dispose/)() | Rilascia le risorse utilizzate dal `VectorLayer`. |
| override [Equals](../../aspose.gis/vectorlayer/equals/)(object) | Determina se l'oggetto specificato è uguale all'oggetto corrente. |
| virtual [FindIndex](../../aspose.gis/vectorlayer/findindex/)(Func&lt;Feature, bool&gt;) | Ricerca l'indice di un [`Feature`](../feature/) secondo la condizione. |
| abstract [GetEnumerator](../../aspose.gis/featuressequence/getenumerator/)() | Restituisce un enumeratore che itera attraverso la collezione. |
| virtual [GetExtent](../../aspose.gis/featuressequence/getextent/)() | Restituisce l'estensione spaziale di questo layer. |
| [Join](../../aspose.gis/vectorlayer/join/)(VectorLayer, JoinOptions) | Unisce un layer al layer corrente. |
| [JoinByGeometry](../../aspose.gis/vectorlayer/joinbygeometry/)(VectorLayer, JoinByGeometryOptions) | Unisce un layer al layer corrente per geometria. |
| [NearestTo](../../aspose.gis/vectorlayer/nearestto/#nearestto)(IPoint) | Restituisce la feature più vicina al punto fornito. |
| [NearestTo](../../aspose.gis/vectorlayer/nearestto/#nearestto_1)(double, double) | Restituisce la feature più vicina alla coordinata fornita. |
| virtual [RemoveAt](../../aspose.gis/vectorlayer/removeat/)(int) | Rimuove la [`Feature`](../feature/) all'indice specificato. |
| virtual [ReplaceAt](../../aspose.gis/vectorlayer/replaceat/)(int, Feature) | Sostituisce la [`Feature`](../feature/) all'indice specificato. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/)(AbstractPath, FileDriver) | Salva la sequenza di feature nel layer. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/)(string, FileDriver) | Salva la sequenza di feature nel layer. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/)(AbstractPath, FileDriver, SavingOptions) | Salva la sequenza di feature nel layer. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/)(string, FileDriver, SavingOptions) | Salva la sequenza di feature nel layer. |
| [SplitTo](../../aspose.gis/featuressequence/splitto/)() | Dividi le feature per tipo di geometria. |
| virtual [UseAttributesIndex](../../aspose.gis/vectorlayer/useattributesindex/#useattributesindex)(AbstractPath, string, bool) | Carica l'indice degli attributi per velocizzare il filtraggio per valore degli attributi nei metodi di filtro come [`WhereGreater`](../featuressequence/wheregreater/). Se l'indice non esiste lo crea prima. Usa *forceRebuild* per forzare la ricreazione dell'indice. |
| [UseAttributesIndex](../../aspose.gis/vectorlayer/useattributesindex/#useattributesindex_1)(string, string, bool) | Carica l'indice degli attributi per velocizzare il filtraggio per valore degli attributi nei metodi di filtro come [`WhereGreater`](../featuressequence/wheregreater/). Se l'indice non esiste lo crea prima. Usa *forceRebuild* per forzare la ricreazione dell'indice. |
| virtual [UseSpatialIndex](../../aspose.gis/vectorlayer/usespatialindex/#usespatialindex)(AbstractPath, bool) | Carica l'indice spaziale per velocizzare il filtraggio per valore degli attributi nei metodi di filtro come [`WhereIntersects`](../featuressequence/whereintersects/) e [`NearestTo`](./nearestto/). Se l'indice non esiste lo crea prima. Usa *forceRebuild* per forzare la ricreazione dell'indice. |
| [UseSpatialIndex](../../aspose.gis/vectorlayer/usespatialindex/#usespatialindex_1)(string, bool) | Carica l'indice spaziale per velocizzare il filtraggio per valore degli attributi nei metodi di filtro come [`WhereIntersects`](../featuressequence/whereintersects/) e [`NearestTo`](./nearestto/). Se l'indice non esiste lo crea prima. Usa *forceRebuild* per forzare la ricreazione dell'indice. |
| virtual [WhereEqual&lt;T&gt;](../../aspose.gis/featuressequence/whereequal/)(string, T) | Seleziona le feature con valore dell'attributo uguale al valore fornito. |
| virtual [WhereGreater&lt;T&gt;](../../aspose.gis/featuressequence/wheregreater/)(string, T) | Seleziona le feature con valore dell'attributo maggiore del valore fornito. |
| virtual [WhereGreaterOrEqual&lt;T&gt;](../../aspose.gis/featuressequence/wheregreaterorequal/)(string, T) | Seleziona le feature con valore dell'attributo maggiore o uguale al valore fornito. |
| virtual [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/)(Extent) | Filtra le feature in base all'estensione. |
| [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/)(FeaturesSequence) | Filtra le feature in base all'unione di tutte le geometrie in un'altra sequenza di feature. |
| virtual [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/)(IGeometry) | Filtra le feature in base alla geometria fornita. |
| virtual [WhereLinq](../../aspose.gis/featuressequence/wherelinq/)(Func&lt;Feature, bool&gt;) | Combina i criteri di selezione in un'unica query usando linq. |
| virtual [WhereNotEqual&lt;T&gt;](../../aspose.gis/featuressequence/wherenotequal/)(string, T) | Seleziona le feature con valore dell'attributo diverso dal valore fornito. |
| virtual [WhereNotNull](../../aspose.gis/featuressequence/wherenotnull/)(string) | Seleziona le feature con attributo diverso da null. |
| virtual [WhereNull](../../aspose.gis/featuressequence/wherenull/)(string) | Seleziona le feature con attributo uguale a null. |
| virtual [WhereSet](../../aspose.gis/featuressequence/whereset/)(string) | Seleziona le feature con attributo impostato. |
| virtual [WhereSmaller&lt;T&gt;](../../aspose.gis/featuressequence/wheresmaller/)(string, T) | Seleziona le feature con valore dell'attributo inferiore al valore fornito. |
| virtual [WhereSmallerOrEqual&lt;T&gt;](../../aspose.gis/featuressequence/wheresmallerorequal/)(string, T) | Seleziona le feature con valore dell'attributo inferiore o uguale al valore fornito. |
| virtual [WhereUnset](../../aspose.gis/featuressequence/whereunset/)(string) | Seleziona le feature dove l'attributo specificato non è impostato. |
| static [Convert](../../aspose.gis/vectorlayer/convert/#convert)(AbstractPath, FileDriver, AbstractPath, FileDriver) | Converti un layer in un formato diverso. |
| static [Convert](../../aspose.gis/vectorlayer/convert/#convert_2)(string, FileDriver, string, FileDriver) | Converti un layer in un formato diverso. |
| static [Convert](../../aspose.gis/vectorlayer/convert/#convert_1)(AbstractPath, FileDriver, AbstractPath, FileDriver, ConversionOptions) | Converti un layer in un formato diverso. |
| static [Convert](../../aspose.gis/vectorlayer/convert/#convert_3)(string, FileDriver, string, FileDriver, ConversionOptions) | Converti un layer in un formato diverso. |

### Vedi anche

* class [FeaturesSequence](../featuressequence/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


