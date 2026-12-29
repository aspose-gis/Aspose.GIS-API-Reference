---
title: "Klasse VectorLayer"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Aspose.Gis.VectorLayer Klasse. Stellt eine Vektorebene dar. Eine Vektorebene ist eine Sammlung geografischer Features, die in einer Datei gespeichert sind."
type: docs
weight: 5050
url: /de/net/aspose.gis/vectorlayer/
---
## VectorLayer class

Stellt eine Vektor-Ebene dar. Eine Vektor-Ebene ist eine Sammlung geografischer Features, die in einer Datei gespeichert sind.

```csharp
public abstract class VectorLayer : FeaturesSequence, IDisposable
```

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| override [Attributes](../../aspose.gis/vectorlayer/attributes/) { get; } | Liefert die Sammlung benutzerdefinierter Attribute für Features in diesem `VectorLayer`. |
| virtual [Count](../../aspose.gis/vectorlayer/count/) { get; } | Liefert die Anzahl der Features in dieser Ebene. |
| abstract [Driver](../../aspose.gis/vectorlayer/driver/) { get; } | Liefert den [`Driver`](./driver/), der diese Ebene erstellt hat. |
| abstract [GeometryType](../../aspose.gis/vectorlayer/geometrytype/) { get; } | Liefert den Typ der Geometrie für die Ebene. |
| virtual [Item](../../aspose.gis/vectorlayer/item/) { get; } | Liefert das [`Feature`](../feature/) am angegebenen Index. |
| abstract [SpatialReferenceSystem](../../aspose.gis/featuressequence/spatialreferencesystem/) { get; } | Liefert das räumliche Referenzsystem dieser Feature-Sequenz. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| static [Create](../../aspose.gis/vectorlayer/create/#create)(AbstractPath, FileDriver) | Erstellt die Ebene und öffnet sie zum Hinzufügen neuer Features. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_4)(string, FileDriver) | Erstellt die Ebene und öffnet sie zum Hinzufügen neuer Features. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_1)(AbstractPath, FileDriver, DriverOptions) | Erstellt die Ebene und öffnet sie zum Hinzufügen neuer Features. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_3)(AbstractPath, FileDriver, SpatialReferenceSystem) | Erstellt die Ebene und öffnet sie zum Anhängen. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_5)(string, FileDriver, DriverOptions) | Erstellt die Ebene und öffnet sie zum Hinzufügen neuer Features. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_7)(string, FileDriver, SpatialReferenceSystem) | Erstellt die Ebene und öffnet sie zum Anhängen. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_2)(AbstractPath, FileDriver, DriverOptions, SpatialReferenceSystem) | Erstellt die Ebene und öffnet sie zum Anhängen. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_6)(string, FileDriver, DriverOptions, SpatialReferenceSystem) | Erstellt die Ebene und öffnet sie zum Anhängen. |
| static [Open](../../aspose.gis/vectorlayer/open/#open)(AbstractPath, FileDriver) | Öffne die Ebene zum Lesen. |
| static [Open](../../aspose.gis/vectorlayer/open/#open_2)(string, FileDriver) | Öffne die Ebene zum Lesen. |
| static [Open](../../aspose.gis/vectorlayer/open/#open_1)(AbstractPath, FileDriver, DriverOptions) | Öffne die Ebene zum Lesen. |
| static [Open](../../aspose.gis/vectorlayer/open/#open_3)(string, FileDriver, DriverOptions) | Öffne die Ebene zum Lesen. |
| virtual [Add](../../aspose.gis/vectorlayer/add/#add)(Feature) | Fügt ein neues Feature zur Ebene hinzu, falls vom [`Driver`](./driver/) des `VectorLayer` unterstützt. |
| virtual [Add](../../aspose.gis/vectorlayer/add/#add_1)(Feature, IFeatureStyle) | Fügt ein neues Feature mit dem angegebenen Stil zur Ebene hinzu, falls vom [`Driver`](./driver/) des `VectorLayer` unterstützt. |
| [AsInMemory](../../aspose.gis/vectorlayer/asinmemory/)() | Erstelle einen Ebenenklon im InMemory-Format. |
| [ConstructFeature](../../aspose.gis/vectorlayer/constructfeature/)() | Erstellt (fügt jedoch nicht zur Ebene hinzu) ein neues Feature mit Attributen, die der Attributsammlung dieser Ebene entsprechen. Nach dem Festlegen der Daten für das Feature verwenden Sie [`Add`](./add/), um das Feature zur Ebene hinzuzufügen. |
| [CopyAttributes](../../aspose.gis/vectorlayer/copyattributes/#copyattributes)(FeaturesSequence) | Kopiert Attribute eines anderen `VectorLayer` in diesen. |
| [CopyAttributes](../../aspose.gis/vectorlayer/copyattributes/#copyattributes_1)(FeaturesSequence, IAttributesConverter) | Kopiert Attribute eines anderen `VectorLayer` in diesen. |
| [Dispose](../../aspose.gis/vectorlayer/dispose/)() | Gibt die vom `VectorLayer` verwendeten Ressourcen frei. |
| override [Equals](../../aspose.gis/vectorlayer/equals/)(object) | Bestimmt, ob das angegebene Objekt dem aktuellen Objekt gleich ist. |
| virtual [FindIndex](../../aspose.gis/vectorlayer/findindex/)(Func&lt;Feature, bool&gt;) | Suche nach einem [`Feature`](../feature/)-Index gemäß der Bedingung. |
| abstract [GetEnumerator](../../aspose.gis/featuressequence/getenumerator/)() | Gibt einen Enumerator zurück, der die Sammlung durchläuft. |
| virtual [GetExtent](../../aspose.gis/featuressequence/getextent/)() | Liefert den räumlichen Umfang dieser Ebene. |
| [Join](../../aspose.gis/vectorlayer/join/)(VectorLayer, JoinOptions) | Fügt eine Ebene zur aktuellen Ebene hinzu. |
| [JoinByGeometry](../../aspose.gis/vectorlayer/joinbygeometry/)(VectorLayer, JoinByGeometryOptions) | Fügt eine Ebene zur aktuellen Ebene anhand der Geometrie hinzu. |
| [NearestTo](../../aspose.gis/vectorlayer/nearestto/#nearestto)(IPoint) | Ermittelt das nächstgelegene Feature zum angegebenen Punkt. |
| [NearestTo](../../aspose.gis/vectorlayer/nearestto/#nearestto_1)(double, double) | Ermittelt das nächstgelegene Feature zu den angegebenen Koordinaten. |
| virtual [RemoveAt](../../aspose.gis/vectorlayer/removeat/)(int) | Entfernt das [`Feature`](../feature/) am angegebenen Index. |
| virtual [ReplaceAt](../../aspose.gis/vectorlayer/replaceat/)(int, Feature) | Ersetzt das [`Feature`](../feature/) am angegebenen Index. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/)(AbstractPath, FileDriver) | Speichert die Feature‑Sequenz in der Ebene. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/)(string, FileDriver) | Speichert die Feature‑Sequenz in der Ebene. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/)(AbstractPath, FileDriver, SavingOptions) | Speichert die Feature‑Sequenz in der Ebene. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/)(string, FileDriver, SavingOptions) | Speichert die Feature‑Sequenz in der Ebene. |
| [SplitTo](../../aspose.gis/featuressequence/splitto/)() | Teilt Features nach Geometrietyp. |
| virtual [UseAttributesIndex](../../aspose.gis/vectorlayer/useattributesindex/#useattributesindex)(AbstractPath, string, bool) | Lädt den Attributindex, um das Filtern nach Attributwerten in Filtermethoden wie [`WhereGreater`](../featuressequence/wheregreater/) zu beschleunigen. Wenn der Index nicht existiert, wird er zuerst erstellt. Verwenden Sie *forceRebuild*, um die Indexerstellung zu erzwingen. |
| [UseAttributesIndex](../../aspose.gis/vectorlayer/useattributesindex/#useattributesindex_1)(string, string, bool) | Lädt den Attributindex, um das Filtern nach Attributwerten in Filtermethoden wie [`WhereGreater`](../featuressequence/wheregreater/) zu beschleunigen. Wenn der Index nicht existiert, wird er zuerst erstellt. Verwenden Sie *forceRebuild*, um die Indexerstellung zu erzwingen. |
| virtual [UseSpatialIndex](../../aspose.gis/vectorlayer/usespatialindex/#usespatialindex)(AbstractPath, bool) | Lädt den räumlichen Index, um das Filtern nach Attributwerten in Filtermethoden wie [`WhereIntersects`](../featuressequence/whereintersects/) und [`NearestTo`](./nearestto/) zu beschleunigen. Wenn der Index nicht existiert, wird er zuerst erstellt. Verwenden Sie *forceRebuild*, um die Indexerstellung zu erzwingen. |
| [UseSpatialIndex](../../aspose.gis/vectorlayer/usespatialindex/#usespatialindex_1)(string, bool) | Lädt den räumlichen Index, um das Filtern nach Attributwerten in Filtermethoden wie [`WhereIntersects`](../featuressequence/whereintersects/) und [`NearestTo`](./nearestto/) zu beschleunigen. Wenn der Index nicht existiert, wird er zuerst erstellt. Verwenden Sie *forceRebuild*, um die Indexerstellung zu erzwingen. |
| virtual [WhereEqual&lt;T&gt;](../../aspose.gis/featuressequence/whereequal/)(string, T) | Wählt Features mit Attributwert, der dem angegebenen Wert entspricht, aus. |
| virtual [WhereGreater&lt;T&gt;](../../aspose.gis/featuressequence/wheregreater/)(string, T) | Wählt Features mit Attributwert, der größer als der angegebene Wert ist, aus. |
| virtual [WhereGreaterOrEqual&lt;T&gt;](../../aspose.gis/featuressequence/wheregreaterorequal/)(string, T) | Wählt Features mit Attributwert, der größer oder gleich dem angegebenen Wert ist, aus. |
| virtual [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/)(Extent) | Filtert Features basierend auf dem Ausdehnungsbereich. |
| [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/)(FeaturesSequence) | Filtert Features basierend auf der Vereinigung aller Geometrien in einer anderen Feature‑Sequenz. |
| virtual [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/)(IGeometry) | Filtert Features basierend auf der angegebenen Geometrie. |
| virtual [WhereLinq](../../aspose.gis/featuressequence/wherelinq/)(Func&lt;Feature, bool&gt;) | Kombiniert Auswahlkriterien zu einer einzigen Abfrage mit linq. |
| virtual [WhereNotEqual&lt;T&gt;](../../aspose.gis/featuressequence/wherenotequal/)(string, T) | Wählt Features mit Attributwert, der nicht dem angegebenen Wert entspricht, aus. |
| virtual [WhereNotNull](../../aspose.gis/featuressequence/wherenotnull/)(string) | Wählt Features mit Attribut, das nicht null ist, aus. |
| virtual [WhereNull](../../aspose.gis/featuressequence/wherenull/)(string) | Wählt Features mit Attribut, das null ist, aus. |
| virtual [WhereSet](../../aspose.gis/featuressequence/whereset/)(string) | Wählt Features mit gesetztem Attribut aus. |
| virtual [WhereSmaller&lt;T&gt;](../../aspose.gis/featuressequence/wheresmaller/)(string, T) | Wählt Features mit Attributwert, der kleiner als der angegebene Wert ist, aus. |
| virtual [WhereSmallerOrEqual&lt;T&gt;](../../aspose.gis/featuressequence/wheresmallerorequal/)(string, T) | Wählt Features mit Attributwert, der kleiner oder gleich dem angegebenen Wert ist, aus. |
| virtual [WhereUnset](../../aspose.gis/featuressequence/whereunset/)(string) | Wählt Features aus, bei denen das angegebene Attribut nicht gesetzt ist. |
| static [Convert](../../aspose.gis/vectorlayer/convert/#convert)(AbstractPath, FileDriver, AbstractPath, FileDriver) | Konvertiert eine Ebene in ein anderes Format. |
| static [Convert](../../aspose.gis/vectorlayer/convert/#convert_2)(string, FileDriver, string, FileDriver) | Konvertiert eine Ebene in ein anderes Format. |
| static [Convert](../../aspose.gis/vectorlayer/convert/#convert_1)(AbstractPath, FileDriver, AbstractPath, FileDriver, ConversionOptions) | Konvertiert eine Ebene in ein anderes Format. |
| static [Convert](../../aspose.gis/vectorlayer/convert/#convert_3)(string, FileDriver, string, FileDriver, ConversionOptions) | Konvertiert eine Ebene in ein anderes Format. |

### Siehe auch

* class [FeaturesSequence](../featuressequence/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


