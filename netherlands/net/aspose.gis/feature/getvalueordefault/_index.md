---
title: "Feature.GetValueOrDefault"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Feature-methode. Haalt de waarde van een attribuut op of DefaultValue als de waarde niet is ingesteld of null is."
type: docs
weight: 40
url: /nl/net/aspose.gis/feature/getvalueordefault/
---
## GetValueOrDefault&lt;T&gt;(string) {#getvalueordefault_1}

Haalt de waarde van een attribuut op, of [`DefaultValue`](../../featureattribute/defaultvalue/) als de waarde niet is ingesteld of `null`.

```csharp
public T GetValueOrDefault<T>(string attributeName)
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

Deze methode converteert de waarde automatisch naar het type dat is opgegeven in de generieke typeparameter.

### Zie ook

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)

---

## GetValueOrDefault(string, object) {#getvalueordefault}

Haalt de waarde van een attribuut op, of [`DefaultValue`](../../featureattribute/defaultvalue/) als de waarde niet is ingesteld of `null`.

```csharp
public object GetValueOrDefault(string attributeName, object defaultValue = null)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| attributeName | String | Naam van het attribuut. |
| defaultValue | Object | De waarde die moet worden geretourneerd als de attribuutwaarde ontbreekt. Standaardwaarde is `null`. |

### Retourwaarde

Waarde van het attribuut.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | De attribuutnaam is `null`. |
| ArgumentException | Het attribuut met deze naam bestaat niet in deze laag. |
| InvalidOperationException | Het attribuut is niet vergrendeld. |
| InvalidOperationException | De waarde van dit attribuut is niet ingesteld voor deze feature. |

### Zie ook

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)

---

## GetValueOrDefault&lt;T&gt;(string, object) {#getvalueordefault_2}

Haalt de waarde van een attribuut op, of [`DefaultValue`](../../featureattribute/defaultvalue/) als de waarde niet is ingesteld of `null`.

```csharp
public T GetValueOrDefault<T>(string attributeName, object defaultValue)
```

| Parameter | Beschrijving |
| --- | --- |
| T | Gewenst type voor de waarde. |
| attributeName | Naam van het attribuut. |
| defaultValue | De waarde die moet worden geretourneerd als de attribuutwaarde ontbreekt. |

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

Deze methode converteert de waarde automatisch naar het type dat is opgegeven in de generieke typeparameter.

### Zie ook

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


