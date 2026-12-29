---
title: "Feature.GetValue"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Feature-methode. Haalt de waarde van een attribuut op"
type: docs
weight: 30
url: /nl/net/aspose.gis/feature/getvalue/
---
## GetValue(string) {#getvalue}

Haalt de waarde van een attribuut op.

```csharp
public object GetValue(string attributeName)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| attributeName | String | Naam van het attribuut. |

### Retourwaarde

Waarde van het attribuut.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | De attribuutnaam is `null`. |
| ArgumentException | Het attribuut met deze naam bestaat niet in deze laag. |
| InvalidOperationException | Het attribuut is niet vergrendeld. |
| InvalidOperationException | De waarde van dit attribuut is niet ingesteld voor deze feature. |

## Opmerkingen

Als de laag niet vereist dat zijn features waarden hebben voor alle attributen die voor de laag zijn gedefinieerd, kan deze methode falen met InvalidOperationException wanneer een ontbrekende waarde wordt opgevraagd. Bij het werken met dergelijke lagen, overweeg het gebruik van [`GetValueOrDefault`](../getvalueordefault/).

### Zie ook

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)

---

## GetValue&lt;T&gt;(string) {#getvalue_1}

Haalt de waarde van een attribuut op.

```csharp
public T GetValue<T>(string attributeName)
```

| Parameter | Beschrijving |
| --- | --- |
| T | Gewenst type voor de waarde. |
| attributeName | Naam van het attribuut. |

### Retourwaarde

Waarde van het attribuut.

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

Deze methode converteert de waarde automatisch naar het type dat wordt gevraagd in de generieke typeparameter.  Als de laag niet vereist dat zijn features waarden hebben voor alle attributen die voor de laag zijn gedefinieerd, kan deze methode falen met InvalidOperationException wanneer een ontbrekende waarde wordt opgevraagd. Bij het werken met dergelijke lagen, overweeg het gebruik van [`GetValueOrDefault`](../getvalueordefault/).

### Zie ook

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


