---
title: "Klass Feature"
second_title: "Aspose.GIS för .NET API-referens"
description: "Aspose.Gis.Feature-klass. Ett geografiskt objekt bestående av en geometri och användardefinierade attribut"
type: docs
weight: 1620
url: /sv/net/aspose.gis/feature/
---
## Feature class

Ett geografiskt objekt bestående av en geometri och användardefinierade attribut.

```csharp
public class Feature
```

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [Geometry](../../aspose.gis/feature/geometry/) { get; set; } | Hämtar eller anger geometri för objektet. Kan inte vara `null`, använd [`Null`](../../aspose.gis.geometries/geometry/null/) för att indikera saknad geometri. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [CopyValues](../../aspose.gis/feature/copyvalues/)(Feature) | Kopierar attributvärden från ett annat objekt. |
| [GetValue](../../aspose.gis/feature/getvalue/#getvalue)(string) | Hämtar värdet på ett attribut. |
| [GetValue&lt;T&gt;](../../aspose.gis/feature/getvalue/#getvalue_1)(string) | Hämtar värdet på ett attribut. |
| [GetValueOrDefault](../../aspose.gis/feature/getvalueordefault/#getvalueordefault)(string, object) | Hämtar värdet på ett attribut, eller [`DefaultValue`](../featureattribute/defaultvalue/) om värdet är odefinierat eller `null`. |
| [GetValueOrDefault&lt;T&gt;](../../aspose.gis/feature/getvalueordefault/#getvalueordefault_1)(string) | Hämtar värdet på ett attribut, eller [`DefaultValue`](../featureattribute/defaultvalue/) om värdet är odefinierat eller `null`. |
| [GetValueOrDefault&lt;T&gt;](../../aspose.gis/feature/getvalueordefault/#getvalueordefault_2)(string, object) | Hämtar värdet på ett attribut, eller [`DefaultValue`](../featureattribute/defaultvalue/) om värdet är odefinierat eller `null`. |
| [GetValues](../../aspose.gis/feature/getvalues/)(object[], object) | Returnerar värdena för alla attribut i en array. |
| [GetValuesDump](../../aspose.gis/feature/getvaluesdump/)(object) | Returnerar värdena för alla attribut i en array. Överväg att använda metoden [`GetValues`](./getvalues/) för att undvika extra minnesallokering. |
| [GetValuesList&lt;T&gt;](../../aspose.gis/feature/getvalueslist/)(string, string, int) | Hämtar värdena för en attributsekvens som en lista. |
| [IsValueNull](../../aspose.gis/feature/isvaluenull/)(string) | Bestämmer om det angivna attributet har satts explicit till `null`. |
| [IsValueSet](../../aspose.gis/feature/isvalueset/)(string) | Kontrollerar om attributvärdet är satt i detta objekt. |
| [SetValue&lt;T&gt;](../../aspose.gis/feature/setvalue/)(string, T) | Sätter ett nytt värde för ett attribut. |
| [SetValueNull](../../aspose.gis/feature/setvaluenull/)(string) | Sätter attributets värde till `null`. |
| [SetValues](../../aspose.gis/feature/setvalues/)(object[]) | Sätter nya värden för alla attribut. Överväg även att använda metoden [`CopyValues`](./copyvalues/) för att effektivisera värdesättning i ett enda anrop. |
| [UnsetValue](../../aspose.gis/feature/unsetvalue/)(string) | Tar bort attributvärdet från detta objekt. |

### Se även

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


