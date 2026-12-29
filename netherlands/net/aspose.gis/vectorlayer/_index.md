---
title: "Klasse VectorLayer"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Aspose.Gis.VectorLayer class. Vertegenwoordigt een vectorlaag. Een vectorlaag is een verzameling geografische objecten opgeslagen in een bestand"
type: docs
weight: 5050
url: /nl/net/aspose.gis/vectorlayer/
---
## VectorLayer class

Stelt een vectorlaag voor. Een vectorlaag is een verzameling geografische objecten, opgeslagen in een bestand.

```csharp
public abstract class VectorLayer : FeaturesSequence, IDisposable
```

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| override [Attributes](../../aspose.gis/vectorlayer/attributes/) { get; } | Haalt de collectie van aangepaste attributen op voor objecten in deze `VectorLayer`. |
| virtual [Count](../../aspose.gis/vectorlayer/count/) { get; } | Haalt het aantal objecten in deze laag op. |
| abstract [Driver](../../aspose.gis/vectorlayer/driver/) { get; } | Haalt de [`Driver`](./driver/) op die deze laag heeft geïnstantiëerd. |
| abstract [GeometryType](../../aspose.gis/vectorlayer/geometrytype/) { get; } | Haalt het type van de geometrie voor de laag op. |
| virtual [Item](../../aspose.gis/vectorlayer/item/) { get; } | Haalt de [`Feature`](../feature/) op op de opgegeven index. |
| abstract [SpatialReferenceSystem](../../aspose.gis/featuressequence/spatialreferencesystem/) { get; } | Haalt het ruimtelijk referentiesysteem op van deze objectenreeks. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| static [Create](../../aspose.gis/vectorlayer/create/#create)(AbstractPath, FileDriver) | Creëert de laag en opent deze voor het toevoegen van nieuwe objecten. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_4)(string, FileDriver) | Creëert de laag en opent deze voor het toevoegen van nieuwe objecten. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_1)(AbstractPath, FileDriver, DriverOptions) | Creëert de laag en opent deze voor het toevoegen van nieuwe objecten. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_3)(AbstractPath, FileDriver, SpatialReferenceSystem) | Maakt de laag aan en opent deze voor toevoegen. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_5)(string, FileDriver, DriverOptions) | Creëert de laag en opent deze voor het toevoegen van nieuwe objecten. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_7)(string, FileDriver, SpatialReferenceSystem) | Maakt de laag aan en opent deze voor toevoegen. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_2)(AbstractPath, FileDriver, DriverOptions, SpatialReferenceSystem) | Maakt de laag aan en opent deze voor toevoegen. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_6)(string, FileDriver, DriverOptions, SpatialReferenceSystem) | Maakt de laag aan en opent deze voor toevoegen. |
| static [Open](../../aspose.gis/vectorlayer/open/#open)(AbstractPath, FileDriver) | Open de laag voor lezen. |
| static [Open](../../aspose.gis/vectorlayer/open/#open_2)(string, FileDriver) | Open de laag voor lezen. |
| static [Open](../../aspose.gis/vectorlayer/open/#open_1)(AbstractPath, FileDriver, DriverOptions) | Open de laag voor lezen. |
| static [Open](../../aspose.gis/vectorlayer/open/#open_3)(string, FileDriver, DriverOptions) | Open de laag voor lezen. |
| virtual [Add](../../aspose.gis/vectorlayer/add/#add)(Feature) | Voegt een nieuw object toe aan de laag, indien ondersteund door de `VectorLayer`'s [`Driver`](./driver/). |
| virtual [Add](../../aspose.gis/vectorlayer/add/#add_1)(Feature, IFeatureStyle) | Voegt een nieuw object met de opgegeven stijl toe aan de laag, indien ondersteund door de `VectorLayer`'s [`Driver`](./driver/). |
| [AsInMemory](../../aspose.gis/vectorlayer/asinmemory/)() | Maak een laagclone aan als het InMemory-formaat. |
| [ConstructFeature](../../aspose.gis/vectorlayer/constructfeature/)() | Creëert (maar voegt niet toe aan de laag) een nieuw object met attributen die overeenkomen met de collectie attributen van deze laag. Wanneer de gegevens voor het object zijn ingesteld, gebruik [`Add`](./add/) om het object aan de laag toe te voegen. |
| [CopyAttributes](../../aspose.gis/vectorlayer/copyattributes/#copyattributes)(FeaturesSequence) | Kopieert attributen van een andere `VectorLayer` naar deze. |
| [CopyAttributes](../../aspose.gis/vectorlayer/copyattributes/#copyattributes_1)(FeaturesSequence, IAttributesConverter) | Kopieert attributen van een andere `VectorLayer` naar deze. |
| [Dispose](../../aspose.gis/vectorlayer/dispose/)() | Vrijgeeft de bronnen die door de `VectorLayer` worden gebruikt. |
| override [Equals](../../aspose.gis/vectorlayer/equals/)(object) | Bepaalt of het opgegeven object gelijk is aan het huidige object. |
| virtual [FindIndex](../../aspose.gis/vectorlayer/findindex/)(Func&lt;Feature, bool&gt;) | Zoekt naar een [`Feature`](../feature/) index volgens de voorwaarde. |
| abstract [GetEnumerator](../../aspose.gis/featuressequence/getenumerator/)() | Retourneert een enumerator die door de collectie iterereert. |
| virtual [GetExtent](../../aspose.gis/featuressequence/getextent/)() | Haalt een ruimtelijke omvang van deze laag op. |
| [Join](../../aspose.gis/vectorlayer/join/)(VectorLayer, JoinOptions) | Voegt een laag samen met de huidige laag. |
| [JoinByGeometry](../../aspose.gis/vectorlayer/joinbygeometry/)(VectorLayer, JoinByGeometryOptions) | Voegt een laag samen met de huidige laag op basis van geometrie. |
| [NearestTo](../../aspose.gis/vectorlayer/nearestto/#nearestto)(IPoint) | Haalt de dichtstbijzijnde feature op voor het opgegeven punt. |
| [NearestTo](../../aspose.gis/vectorlayer/nearestto/#nearestto_1)(double, double) | Haalt de dichtstbijzijnde feature op voor de opgegeven coördinaat. |
| virtual [RemoveAt](../../aspose.gis/vectorlayer/removeat/)(int) | Verwijder de [`Feature`](../feature/) op de opgegeven index. |
| virtual [ReplaceAt](../../aspose.gis/vectorlayer/replaceat/)(int, Feature) | Vervang de [`Feature`](../feature/) op de opgegeven index. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/)(AbstractPath, FileDriver) | Slaat de features-reeks op in de laag. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/)(string, FileDriver) | Slaat de features-reeks op in de laag. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/)(AbstractPath, FileDriver, SavingOptions) | Slaat de features-reeks op in de laag. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/)(string, FileDriver, SavingOptions) | Slaat de features-reeks op in de laag. |
| [SplitTo](../../aspose.gis/featuressequence/splitto/)() | Splits features op geometrie-type. |
| virtual [UseAttributesIndex](../../aspose.gis/vectorlayer/useattributesindex/#useattributesindex)(AbstractPath, string, bool) | Laadt attribuutindex om het filteren op attribuutwaarden te versnellen in filtermethoden zoals [`WhereGreater`](../featuressequence/wheregreater/). Als het index niet bestaat, wordt deze eerst aangemaakt. Gebruik *forceRebuild* om de index opnieuw te bouwen. |
| [UseAttributesIndex](../../aspose.gis/vectorlayer/useattributesindex/#useattributesindex_1)(string, string, bool) | Laadt attribuutindex om het filteren op attribuutwaarden te versnellen in filtermethoden zoals [`WhereGreater`](../featuressequence/wheregreater/). Als het index niet bestaat, wordt deze eerst aangemaakt. Gebruik *forceRebuild* om de index opnieuw te bouwen. |
| virtual [UseSpatialIndex](../../aspose.gis/vectorlayer/usespatialindex/#usespatialindex)(AbstractPath, bool) | Laadt ruimtelijk index om het filteren op attribuutwaarden te versnellen in filtermethoden zoals [`WhereIntersects`](../featuressequence/whereintersects/) en [`NearestTo`](./nearestto/). Als het index niet bestaat, wordt deze eerst aangemaakt. Gebruik *forceRebuild* om de index opnieuw te bouwen. |
| [UseSpatialIndex](../../aspose.gis/vectorlayer/usespatialindex/#usespatialindex_1)(string, bool) | Laadt ruimtelijk index om het filteren op attribuutwaarden te versnellen in filtermethoden zoals [`WhereIntersects`](../featuressequence/whereintersects/) en [`NearestTo`](./nearestto/). Als het index niet bestaat, wordt deze eerst aangemaakt. Gebruik *forceRebuild* om de index opnieuw te bouwen. |
| virtual [WhereEqual&lt;T&gt;](../../aspose.gis/featuressequence/whereequal/)(string, T) | Selecteert features met attribuutwaarde gelijk aan de opgegeven waarde. |
| virtual [WhereGreater&lt;T&gt;](../../aspose.gis/featuressequence/wheregreater/)(string, T) | Selecteert features met attribuutwaarde groter dan de opgegeven waarde. |
| virtual [WhereGreaterOrEqual&lt;T&gt;](../../aspose.gis/featuressequence/wheregreaterorequal/)(string, T) | Selecteert features met attribuutwaarde groter dan of gelijk aan de opgegeven waarde. |
| virtual [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/)(Extent) | Filtert features op basis van de extent. |
| [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/)(FeaturesSequence) | Filtert features op basis van de unie van alle geometrieën in een andere features-reeks. |
| virtual [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/)(IGeometry) | Filtert features op basis van de opgegeven geometrie. |
| virtual [WhereLinq](../../aspose.gis/featuressequence/wherelinq/)(Func&lt;Feature, bool&gt;) | Combineert selectiecriteria tot één query met behulp van linq. |
| virtual [WhereNotEqual&lt;T&gt;](../../aspose.gis/featuressequence/wherenotequal/)(string, T) | Selecteert features met attribuutwaarde die niet gelijk is aan de opgegeven waarde. |
| virtual [WhereNotNull](../../aspose.gis/featuressequence/wherenotnull/)(string) | Selecteert features met attribuut dat niet gelijk is aan null. |
| virtual [WhereNull](../../aspose.gis/featuressequence/wherenull/)(string) | Selecteert features met attribuut gelijk aan null. |
| virtual [WhereSet](../../aspose.gis/featuressequence/whereset/)(string) | Selecteert features met een ingesteld attribuut. |
| virtual [WhereSmaller&lt;T&gt;](../../aspose.gis/featuressequence/wheresmaller/)(string, T) | Selecteert features met attribuutwaarde kleiner dan de opgegeven waarde. |
| virtual [WhereSmallerOrEqual&lt;T&gt;](../../aspose.gis/featuressequence/wheresmallerorequal/)(string, T) | Selecteert features met attribuutwaarde kleiner dan of gelijk aan de opgegeven waarde. |
| virtual [WhereUnset](../../aspose.gis/featuressequence/whereunset/)(string) | Selecteert features waarbij het opgegeven attribuut niet is ingesteld. |
| static [Convert](../../aspose.gis/vectorlayer/convert/#convert)(AbstractPath, FileDriver, AbstractPath, FileDriver) | Converteer een laag naar een ander formaat. |
| static [Convert](../../aspose.gis/vectorlayer/convert/#convert_2)(string, FileDriver, string, FileDriver) | Converteer een laag naar een ander formaat. |
| static [Convert](../../aspose.gis/vectorlayer/convert/#convert_1)(AbstractPath, FileDriver, AbstractPath, FileDriver, ConversionOptions) | Converteer een laag naar een ander formaat. |
| static [Convert](../../aspose.gis/vectorlayer/convert/#convert_3)(string, FileDriver, string, FileDriver, ConversionOptions) | Converteer een laag naar een ander formaat. |

### Zie ook

* class [FeaturesSequence](../featuressequence/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


