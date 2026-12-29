---
title: "Feature.GetValueOrDefault"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Feature-Methode. Gibt den Wert eines Attributs zurück oder DefaultValue, wenn der Wert nicht gesetzt oder null ist."
type: docs
weight: 40
url: /de/net/aspose.gis/feature/getvalueordefault/
---
## GetValueOrDefault&lt;T&gt;(string) {#getvalueordefault_1}

Gibt den Wert eines Attributs zurück, oder [`DefaultValue`](../../featureattribute/defaultvalue/), wenn der Wert nicht gesetzt oder `null` ist.

```csharp
public T GetValueOrDefault<T>(string attributeName)
```

| Parameter | Beschreibung |
| --- | --- |
| T | Gewünschter Typ für den Wert. |
| attributeName | Name des Attributs. |

### Rückgabewert

Wert des Attributs.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Der Attributname ist `null`. |
| ArgumentException | Das Attribut mit diesem Namen existiert in dieser Ebene nicht. |
| InvalidOperationException | Das Attribut ist nicht gesperrt. |
| InvalidOperationException | Der Wert dieses Attributs ist für dieses Feature nicht gesetzt. |
| InvalidCastException | Der angeforderte Typ implementiert IConvertible nicht. |
| InvalidCastException | Der Wert des Attributs ist `null`, aber der angeforderte Typ ist ein Werttyp. |
| FormatException | Die Konvertierung ist fehlgeschlagen, weil der Wert ein falsches Format hat. |
| OverflowException | Die Konvertierung ist wegen Überlauf fehlgeschlagen. |

## Bemerkungen

Diese Methode konvertiert den Wert automatisch in den im generischen Typparameter angeforderten Typ.

### Siehe auch

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)

---

## GetValueOrDefault(string, object) {#getvalueordefault}

Gibt den Wert eines Attributs zurück, oder [`DefaultValue`](../../featureattribute/defaultvalue/), wenn der Wert nicht gesetzt oder `null` ist.

```csharp
public object GetValueOrDefault(string attributeName, object defaultValue = null)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| attributeName | String | Name des Attributs. |
| defaultValue | Objekt | Der zurückzugebende Wert, wenn der Attributwert fehlt. Der Standardwert ist `null`. |

### Rückgabewert

Wert des Attributs.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Der Attributname ist `null`. |
| ArgumentException | Das Attribut mit diesem Namen existiert in dieser Ebene nicht. |
| InvalidOperationException | Das Attribut ist nicht gesperrt. |
| InvalidOperationException | Der Wert dieses Attributs ist für dieses Feature nicht gesetzt. |

### Siehe auch

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)

---

## GetValueOrDefault&lt;T&gt;(string, object) {#getvalueordefault_2}

Gibt den Wert eines Attributs zurück, oder [`DefaultValue`](../../featureattribute/defaultvalue/), wenn der Wert nicht gesetzt oder `null` ist.

```csharp
public T GetValueOrDefault<T>(string attributeName, object defaultValue)
```

| Parameter | Beschreibung |
| --- | --- |
| T | Gewünschter Typ für den Wert. |
| attributeName | Name des Attributs. |
| defaultValue | Der zurückzugebende Wert, wenn der Attributwert fehlt. |

### Rückgabewert

Wert des Attributs.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Der Attributname ist `null`. |
| ArgumentException | Das Attribut mit diesem Namen existiert in dieser Ebene nicht. |
| InvalidOperationException | Das Attribut ist nicht gesperrt. |
| InvalidOperationException | Der Wert dieses Attributs ist für dieses Feature nicht gesetzt. |
| InvalidCastException | Der angeforderte Typ implementiert IConvertible nicht. |
| InvalidCastException | Der Wert des Attributs ist `null`, aber der angeforderte Typ ist ein Werttyp. |
| FormatException | Die Konvertierung ist fehlgeschlagen, weil der Wert ein falsches Format hat. |
| OverflowException | Die Konvertierung ist wegen Überlauf fehlgeschlagen. |

## Bemerkungen

Diese Methode konvertiert den Wert automatisch in den im generischen Typparameter angeforderten Typ.

### Siehe auch

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


