---
title: "Klasse Feature"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Aspose.Gis.Feature Klasse. Ein geografisches Feature, das aus einer Geometrie und benutzerdefinierten Attributen besteht."
type: docs
weight: 1620
url: /de/net/aspose.gis/feature/
---
## Feature class

Ein geografisches Feature, das aus einer Geometrie und benutzerdefinierten Attributen besteht.

```csharp
public class Feature
```

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [Geometry](../../aspose.gis/feature/geometry/) { get; set; } | Liest oder setzt die Geometrie des Features. Darf nicht `null` sein, verwenden Sie [`Null`](../../aspose.gis.geometries/geometry/null/), um fehlende Geometrie anzuzeigen. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| [CopyValues](../../aspose.gis/feature/copyvalues/)(Feature) | Kopiert Attributwerte von einem anderen Feature. |
| [GetValue](../../aspose.gis/feature/getvalue/#getvalue)(string) | Liest den Wert eines Attributs. |
| [GetValue&lt;T&gt;](../../aspose.gis/feature/getvalue/#getvalue_1)(string) | Liest den Wert eines Attributs. |
| [GetValueOrDefault](../../aspose.gis/feature/getvalueordefault/#getvalueordefault)(string, object) | Liest den Wert eines Attributs oder [`DefaultValue`](../featureattribute/defaultvalue/), wenn der Wert nicht gesetzt oder `null` ist. |
| [GetValueOrDefault&lt;T&gt;](../../aspose.gis/feature/getvalueordefault/#getvalueordefault_1)(string) | Liest den Wert eines Attributs oder [`DefaultValue`](../featureattribute/defaultvalue/), wenn der Wert nicht gesetzt oder `null` ist. |
| [GetValueOrDefault&lt;T&gt;](../../aspose.gis/feature/getvalueordefault/#getvalueordefault_2)(string, object) | Liest den Wert eines Attributs oder [`DefaultValue`](../featureattribute/defaultvalue/), wenn der Wert nicht gesetzt oder `null` ist. |
| [GetValues](../../aspose.gis/feature/getvalues/)(object[], object) | Gibt die Werte aller Attribute in einem Array zurück. |
| [GetValuesDump](../../aspose.gis/feature/getvaluesdump/)(object) | Gibt die Werte aller Attribute in einem Array zurück. Erwägen Sie die Verwendung der Methode [`GetValues`](./getvalues/), um zusätzliche Speicherzuweisungen zu vermeiden. |
| [GetValuesList&lt;T&gt;](../../aspose.gis/feature/getvalueslist/)(string, string, int) | Liest die Werte einer Attributsequenz als Liste. |
| [IsValueNull](../../aspose.gis/feature/isvaluenull/)(string) | Bestimmt, ob das angegebene Attribut explizit auf den Wert `null` gesetzt wurde. |
| [IsValueSet](../../aspose.gis/feature/isvalueset/)(string) | Prüft, ob der Attributwert in diesem Feature gesetzt ist. |
| [SetValue&lt;T&gt;](../../aspose.gis/feature/setvalue/)(string, T) | Setzt einen neuen Wert für ein Attribut. |
| [SetValueNull](../../aspose.gis/feature/setvaluenull/)(string) | Setzt den Wert des Attributs auf `null`. |
| [SetValues](../../aspose.gis/feature/setvalues/)(object[]) | Setzt neue Werte für alle Attribute. Erwägen Sie außerdem die Verwendung der Methode [`CopyValues`](./copyvalues/), um das Setzen von Werten in einem Aufruf zu vereinfachen. |
| [UnsetValue](../../aspose.gis/feature/unsetvalue/)(string) | Entfernt den Attributwert aus diesem Feature. |

### Siehe auch

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


