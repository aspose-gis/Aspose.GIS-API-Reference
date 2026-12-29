---
title: "Klasse FeaturesSequence"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Aspose.Gis.FeaturesSequence Klasse. FeaturesSequence stellt eine Menge von Vektor-Features dar."
type: docs
weight: 1660
url: /de/net/aspose.gis/featuressequence/
---
## FeaturesSequence class

`FeaturesSequence` stellt eine Menge von Vektor-Features dar.

```csharp
public abstract class FeaturesSequence : IEnumerable<Feature>
```

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| abstract [Attributes](../../aspose.gis/featuressequence/attributes/) { get; } | Ruft die Sammlung benutzerdefinierter Attribute für Features in diesem [`VectorLayer`](../vectorlayer/) ab. |
| abstract [SpatialReferenceSystem](../../aspose.gis/featuressequence/spatialreferencesystem/) { get; } | Liefert das räumliche Referenzsystem dieser Feature-Sequenz. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| abstract [GetEnumerator](../../aspose.gis/featuressequence/getenumerator/)() | Gibt einen Enumerator zurück, der die Sammlung durchläuft. |
| virtual [GetExtent](../../aspose.gis/featuressequence/getextent/)() | Liefert den räumlichen Umfang dieser Ebene. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/#saveto)(AbstractPath, FileDriver) | Speichert die Feature‑Sequenz in der Ebene. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/#saveto_2)(string, FileDriver) | Speichert die Feature‑Sequenz in der Ebene. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/#saveto_1)(AbstractPath, FileDriver, SavingOptions) | Speichert die Feature‑Sequenz in der Ebene. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/#saveto_3)(string, FileDriver, SavingOptions) | Speichert die Feature‑Sequenz in der Ebene. |
| [SplitTo](../../aspose.gis/featuressequence/splitto/)() | Teilt Features nach Geometrietyp. |
| virtual [WhereEqual&lt;T&gt;](../../aspose.gis/featuressequence/whereequal/)(string, T) | Wählt Features mit Attributwert, der dem angegebenen Wert entspricht, aus. |
| virtual [WhereGreater&lt;T&gt;](../../aspose.gis/featuressequence/wheregreater/)(string, T) | Wählt Features mit Attributwert, der größer als der angegebene Wert ist, aus. |
| virtual [WhereGreaterOrEqual&lt;T&gt;](../../aspose.gis/featuressequence/wheregreaterorequal/)(string, T) | Wählt Features mit Attributwert, der größer oder gleich dem angegebenen Wert ist, aus. |
| virtual [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/#whereintersects)(Extent) | Filtert Features basierend auf dem Ausdehnungsbereich. |
| [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/#whereintersects_1)(FeaturesSequence) | Filtert Features basierend auf der Vereinigung aller Geometrien in einer anderen Feature‑Sequenz. |
| virtual [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/#whereintersects_2)(IGeometry) | Filtert Features basierend auf der angegebenen Geometrie. |
| virtual [WhereLinq](../../aspose.gis/featuressequence/wherelinq/)(Func&lt;Feature, bool&gt;) | Kombiniert Auswahlkriterien zu einer einzigen Abfrage mit linq. |
| virtual [WhereNotEqual&lt;T&gt;](../../aspose.gis/featuressequence/wherenotequal/)(string, T) | Wählt Features mit Attributwert, der nicht dem angegebenen Wert entspricht, aus. |
| virtual [WhereNotNull](../../aspose.gis/featuressequence/wherenotnull/)(string) | Wählt Features mit Attribut, das nicht null ist, aus. |
| virtual [WhereNull](../../aspose.gis/featuressequence/wherenull/)(string) | Wählt Features mit Attribut, das null ist, aus. |
| virtual [WhereSet](../../aspose.gis/featuressequence/whereset/)(string) | Wählt Features mit gesetztem Attribut aus. |
| virtual [WhereSmaller&lt;T&gt;](../../aspose.gis/featuressequence/wheresmaller/)(string, T) | Wählt Features mit Attributwert, der kleiner als der angegebene Wert ist, aus. |
| virtual [WhereSmallerOrEqual&lt;T&gt;](../../aspose.gis/featuressequence/wheresmallerorequal/)(string, T) | Wählt Features mit Attributwert, der kleiner oder gleich dem angegebenen Wert ist, aus. |
| virtual [WhereUnset](../../aspose.gis/featuressequence/whereunset/)(string) | Wählt Features aus, bei denen das angegebene Attribut nicht gesetzt ist. |

### Siehe auch

* class [Feature](../feature/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


