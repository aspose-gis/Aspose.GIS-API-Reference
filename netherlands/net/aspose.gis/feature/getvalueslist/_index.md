---
title: "Feature.GetValuesList"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Feature-methode. Haalt de waarden van een attributenreeks op als een lijst."
type: docs
weight: 70
url: /nl/net/aspose.gis/feature/getvalueslist/
---
## Feature.GetValuesList&lt;T&gt; method

Haalt de waarden van een attribuutreeks op als een lijst.

```csharp
public List<T> GetValuesList<T>(string attributeName, string separator, int count = 0)
```

| Parameter | Beschrijving |
| --- | --- |
| T | Gewenst type voor de waarden. |
| attributeName | Naam van het attribuut. |
| separator | Een string die wordt gebruikt om de attribuutnaam en de indexwaarde van de reeks te scheiden. |
| count | Aantal waarden om te retourneren (ontbrekende waarden worden ingevuld als null). |

### Retourwaarde

Lijst van waarden van de attributen waarvan de namen verschillen per indexwaarde van de reeks.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | De attribuutnaam is `null`. |
| ArgumentException | Het attribuut met deze naam bestaat niet in deze laag. |
| InvalidOperationException | Het attribuut is niet vergrendeld. |
| InvalidOperationException | De waarde van dit attribuut is niet ingesteld voor deze feature. |
| InvalidCastException | Het aangevraagde type implementeert IConvertible niet. |
| InvalidCastException | De waarde van het attribuut is `null`, maar het aangevraagde type is een waardetype. |
| FormatException | Conversie mislukt omdat de waarde een onjuist formaat heeft. |
| OverflowException | Conversie mislukt door een overflow. |

## Opmerkingen

Dit gebruikt [`GetValue`](../getvalue/) om een enkele waarde op te halen. Dus converteert deze methode de waarde automatisch naar het type dat wordt gevraagd in de generieke typeparameter. Als een attribuut met index 0 niet wordt gevonden, wordt een ArgumentException gegenereerd.

### Zie ook

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


