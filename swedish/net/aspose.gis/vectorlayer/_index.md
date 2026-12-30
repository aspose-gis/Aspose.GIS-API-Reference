---
title: "Klass VectorLayer"
second_title: "Aspose.GIS för .NET API-referens"
description: "Aspose.Gis.VectorLayer-klass. Representerar ett vektorlager. Ett vektorlager är en samling geografiska funktioner lagrade i en fil"
type: docs
weight: 5050
url: /sv/net/aspose.gis/vectorlayer/
---
## VectorLayer class

Representerar ett vektorlager. Ett vektorlager är en samling geografiska objekt, lagrade i en fil.

```csharp
public abstract class VectorLayer : FeaturesSequence, IDisposable
```

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| override [Attributes](../../aspose.gis/vectorlayer/attributes/) { get; } | Hämtar samlingen av anpassade attribut för funktioner i detta `VectorLayer`. |
| virtual [Count](../../aspose.gis/vectorlayer/count/) { get; } | Hämtar antalet funktioner i detta lager. |
| abstract [Driver](../../aspose.gis/vectorlayer/driver/) { get; } | Hämtar den [`Driver`](./driver/) som skapade detta lager. |
| abstract [GeometryType](../../aspose.gis/vectorlayer/geometrytype/) { get; } | Hämtar typen av geometrin för lagret. |
| virtual [Item](../../aspose.gis/vectorlayer/item/) { get; } | Hämtar [`Feature`](../feature/) på det angivna indexet. |
| abstract [SpatialReferenceSystem](../../aspose.gis/featuressequence/spatialreferencesystem/) { get; } | Hämtar det rumsliga referenssystemet för denna funktionssekvens. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| static [Create](../../aspose.gis/vectorlayer/create/#create)(AbstractPath, FileDriver) | Skapar lagret och öppnar det för att lägga till nya funktioner. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_4)(string, FileDriver) | Skapar lagret och öppnar det för att lägga till nya funktioner. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_1)(AbstractPath, FileDriver, DriverOptions) | Skapar lagret och öppnar det för att lägga till nya funktioner. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_3)(AbstractPath, FileDriver, SpatialReferenceSystem) | Skapar lagret och öppnar det för tillägg. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_5)(string, FileDriver, DriverOptions) | Skapar lagret och öppnar det för att lägga till nya funktioner. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_7)(string, FileDriver, SpatialReferenceSystem) | Skapar lagret och öppnar det för tillägg. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_2)(AbstractPath, FileDriver, DriverOptions, SpatialReferenceSystem) | Skapar lagret och öppnar det för tillägg. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_6)(string, FileDriver, DriverOptions, SpatialReferenceSystem) | Skapar lagret och öppnar det för tillägg. |
| static [Open](../../aspose.gis/vectorlayer/open/#open)(AbstractPath, FileDriver) | Öppna lagret för läsning. |
| static [Open](../../aspose.gis/vectorlayer/open/#open_2)(string, FileDriver) | Öppna lagret för läsning. |
| static [Open](../../aspose.gis/vectorlayer/open/#open_1)(AbstractPath, FileDriver, DriverOptions) | Öppna lagret för läsning. |
| static [Open](../../aspose.gis/vectorlayer/open/#open_3)(string, FileDriver, DriverOptions) | Öppna lagret för läsning. |
| virtual [Add](../../aspose.gis/vectorlayer/add/#add)(Feature) | Lägger till en ny funktion i lagret, om den stöds av `VectorLayer`'s [`Driver`](./driver/). |
| virtual [Add](../../aspose.gis/vectorlayer/add/#add_1)(Feature, IFeatureStyle) | Lägger till en ny funktion med den angivna stilen i lagret, om den stöds av `VectorLayer`'s [`Driver`](./driver/). |
| [AsInMemory](../../aspose.gis/vectorlayer/asinmemory/)() | Skapa ett lagerklon som InMemory-format. |
| [ConstructFeature](../../aspose.gis/vectorlayer/constructfeature/)() | Skapar (men lägger inte till i lagret) en ny funktion med attribut som matchar samlingen av attribut i detta lager. När du är klar med att sätta data för funktionen, använd [`Add`](./add/) för att lägga till funktionen i lagret. |
| [CopyAttributes](../../aspose.gis/vectorlayer/copyattributes/#copyattributes)(FeaturesSequence) | Kopierar attribut från annan `VectorLayer` till denna. |
| [CopyAttributes](../../aspose.gis/vectorlayer/copyattributes/#copyattributes_1)(FeaturesSequence, IAttributesConverter) | Kopierar attribut från annan `VectorLayer` till denna. |
| [Dispose](../../aspose.gis/vectorlayer/dispose/)() | Frigör resurserna som används av `VectorLayer`. |
| override [Equals](../../aspose.gis/vectorlayer/equals/)(object) | Bestämmer om det angivna objektet är lika med det aktuella objektet. |
| virtual [FindIndex](../../aspose.gis/vectorlayer/findindex/)(Func&lt;Feature, bool&gt;) | Söker efter ett [`Feature`](../feature/)‑index enligt villkoret. |
| abstract [GetEnumerator](../../aspose.gis/featuressequence/getenumerator/)() | Returnerar en enumerator som itererar genom samlingen. |
| virtual [GetExtent](../../aspose.gis/featuressequence/getextent/)() | Hämtar ett rumsligt omfång för detta lager. |
| [Join](../../aspose.gis/vectorlayer/join/)(VectorLayer, JoinOptions) | Förenar ett lager med det aktuella lagret. |
| [JoinByGeometry](../../aspose.gis/vectorlayer/joinbygeometry/)(VectorLayer, JoinByGeometryOptions) | Förenar ett lager med det aktuella lagret via geometri. |
| [NearestTo](../../aspose.gis/vectorlayer/nearestto/#nearestto)(IPoint) | Hämtar det närmaste objektet till den angivna punkten. |
| [NearestTo](../../aspose.gis/vectorlayer/nearestto/#nearestto_1)(double, double) | Hämtar det närmaste objektet till den angivna koordinaten. |
| virtual [RemoveAt](../../aspose.gis/vectorlayer/removeat/)(int) | Ta bort [`Feature`](../feature/) på det angivna indexet. |
| virtual [ReplaceAt](../../aspose.gis/vectorlayer/replaceat/)(int, Feature) | Ersätt [`Feature`](../feature/) på det angivna indexet. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/)(AbstractPath, FileDriver) | Sparar sekvensen av objekt till lagret. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/)(string, FileDriver) | Sparar sekvensen av objekt till lagret. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/)(AbstractPath, FileDriver, SavingOptions) | Sparar sekvensen av objekt till lagret. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/)(string, FileDriver, SavingOptions) | Sparar sekvensen av objekt till lagret. |
| [SplitTo](../../aspose.gis/featuressequence/splitto/)() | Dela upp objekt efter geometrityp. |
| virtual [UseAttributesIndex](../../aspose.gis/vectorlayer/useattributesindex/#useattributesindex)(AbstractPath, string, bool) | Laddar attributindex för att snabba upp filtrering efter attributvärde i filtermetoder som [`WhereGreater`](../featuressequence/wheregreater/). Om indexet inte finns skapas det först. Använd *forceRebuild* för att tvinga indexåterskapning. |
| [UseAttributesIndex](../../aspose.gis/vectorlayer/useattributesindex/#useattributesindex_1)(string, string, bool) | Laddar attributindex för att snabba upp filtrering efter attributvärde i filtermetoder som [`WhereGreater`](../featuressequence/wheregreater/). Om indexet inte finns skapas det först. Använd *forceRebuild* för att tvinga indexåterskapning. |
| virtual [UseSpatialIndex](../../aspose.gis/vectorlayer/usespatialindex/#usespatialindex)(AbstractPath, bool) | Laddar spatialt index för att snabba upp filtrering efter attributvärde i filtermetoder som [`WhereIntersects`](../featuressequence/whereintersects/) och [`NearestTo`](./nearestto/). Om indexet inte finns skapas det först. Använd *forceRebuild* för att tvinga indexåterskapning. |
| [UseSpatialIndex](../../aspose.gis/vectorlayer/usespatialindex/#usespatialindex_1)(string, bool) | Laddar spatialt index för att snabba upp filtrering efter attributvärde i filtermetoder som [`WhereIntersects`](../featuressequence/whereintersects/) och [`NearestTo`](./nearestto/). Om indexet inte finns skapas det först. Använd *forceRebuild* för att tvinga indexåterskapning. |
| virtual [WhereEqual&lt;T&gt;](../../aspose.gis/featuressequence/whereequal/)(string, T) | Väljer objekt med attributvärde lika med det angivna värdet. |
| virtual [WhereGreater&lt;T&gt;](../../aspose.gis/featuressequence/wheregreater/)(string, T) | Väljer objekt med attributvärde större än det angivna värdet. |
| virtual [WhereGreaterOrEqual&lt;T&gt;](../../aspose.gis/featuressequence/wheregreaterorequal/)(string, T) | Väljer objekt med attributvärde större än eller lika med det angivna värdet. |
| virtual [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/)(Extent) | Filtrerar objekt baserat på omfattningen. |
| [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/)(FeaturesSequence) | Filtrerar objekt baserat på unionen av alla geometrier i en annan objektsekvens. |
| virtual [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/)(IGeometry) | Filtrerar objekt baserat på den angivna geometrin. |
| virtual [WhereLinq](../../aspose.gis/featuressequence/wherelinq/)(Func&lt;Feature, bool&gt;) | Kombinerar urvalskriterier till en enda fråga med linq. |
| virtual [WhereNotEqual&lt;T&gt;](../../aspose.gis/featuressequence/wherenotequal/)(string, T) | Väljer objekt med attributvärde som inte är lika med det angivna värdet. |
| virtual [WhereNotNull](../../aspose.gis/featuressequence/wherenotnull/)(string) | Väljer objekt med attribut som inte är null. |
| virtual [WhereNull](../../aspose.gis/featuressequence/wherenull/)(string) | Väljer objekt med attribut lika med null. |
| virtual [WhereSet](../../aspose.gis/featuressequence/whereset/)(string) | Väljer objekt med attribut satt. |
| virtual [WhereSmaller&lt;T&gt;](../../aspose.gis/featuressequence/wheresmaller/)(string, T) | Väljer objekt med attributvärde mindre än det angivna värdet. |
| virtual [WhereSmallerOrEqual&lt;T&gt;](../../aspose.gis/featuressequence/wheresmallerorequal/)(string, T) | Väljer objekt med attributvärde mindre än eller lika med det angivna värdet. |
| virtual [WhereUnset](../../aspose.gis/featuressequence/whereunset/)(string) | Väljer objekt där angivet attribut inte är satt. |
| static [Convert](../../aspose.gis/vectorlayer/convert/#convert)(AbstractPath, FileDriver, AbstractPath, FileDriver) | Konvertera ett lager till ett annat format. |
| static [Convert](../../aspose.gis/vectorlayer/convert/#convert_2)(string, FileDriver, string, FileDriver) | Konvertera ett lager till ett annat format. |
| static [Convert](../../aspose.gis/vectorlayer/convert/#convert_1)(AbstractPath, FileDriver, AbstractPath, FileDriver, ConversionOptions) | Konvertera ett lager till ett annat format. |
| static [Convert](../../aspose.gis/vectorlayer/convert/#convert_3)(string, FileDriver, string, FileDriver, ConversionOptions) | Konvertera ett lager till ett annat format. |

### Se även

* class [FeaturesSequence](../featuressequence/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


