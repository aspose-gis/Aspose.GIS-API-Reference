---
title: "Feature.GetValueOrDefault"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo Feature. Ottiene il valore di un attributo o DefaultValue se il valore non è impostato o è null"
type: docs
weight: 40
url: /it/net/aspose.gis/feature/getvalueordefault/
---
## GetValueOrDefault&lt;T&gt;(string) {#getvalueordefault_1}

Ottiene il valore di un attributo, o [`DefaultValue`](../../featureattribute/defaultvalue/) se il valore non è impostato o è `null`.

```csharp
public T GetValueOrDefault<T>(string attributeName)
```

| Parametro | Descrizione |
| --- | --- |
| T | Tipo desiderato per il valore. |
| attributeName | Nome dell'attributo. |

### Valore di ritorno

Valore dell'attributo.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | Il nome dell'attributo è `null`. |
| ArgumentException | L'attributo con questo nome non esiste in questo livello. |
| InvalidOperationException | L'attributo non è bloccato. |
| InvalidOperationException | Il valore di questo attributo non è impostato per questa feature. |
| InvalidCastException | Il tipo richiesto non implementa IConvertible. |
| InvalidCastException | Il valore dell'attributo è `null`, ma il tipo richiesto è un tipo valore. |
| FormatException | Conversione fallita perché il valore è in formato errato. |
| OverflowException | Conversione fallita a causa di overflow. |

## Osservazioni

Questo metodo converte automaticamente il valore al tipo richiesto nel parametro di tipo generico.

### Vedi anche

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)

---

## GetValueOrDefault(string, object) {#getvalueordefault}

Ottiene il valore di un attributo, o [`DefaultValue`](../../featureattribute/defaultvalue/) se il valore non è impostato o è `null`.

```csharp
public object GetValueOrDefault(string attributeName, object defaultValue = null)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| attributeName | String | Nome dell'attributo. |
| defaultValue | Oggetto | Il valore da restituire se il valore dell'attributo è mancante. Il valore predefinito è `null`. |

### Valore di ritorno

Valore dell'attributo.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | Il nome dell'attributo è `null`. |
| ArgumentException | L'attributo con questo nome non esiste in questo livello. |
| InvalidOperationException | L'attributo non è bloccato. |
| InvalidOperationException | Il valore di questo attributo non è impostato per questa feature. |

### Vedi anche

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)

---

## GetValueOrDefault&lt;T&gt;(string, object) {#getvalueordefault_2}

Ottiene il valore di un attributo, o [`DefaultValue`](../../featureattribute/defaultvalue/) se il valore non è impostato o è `null`.

```csharp
public T GetValueOrDefault<T>(string attributeName, object defaultValue)
```

| Parametro | Descrizione |
| --- | --- |
| T | Tipo desiderato per il valore. |
| attributeName | Nome dell'attributo. |
| defaultValue | Il valore da restituire se il valore dell'attributo è mancante. |

### Valore di ritorno

Valore dell'attributo.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | Il nome dell'attributo è `null`. |
| ArgumentException | L'attributo con questo nome non esiste in questo livello. |
| InvalidOperationException | L'attributo non è bloccato. |
| InvalidOperationException | Il valore di questo attributo non è impostato per questa feature. |
| InvalidCastException | Il tipo richiesto non implementa IConvertible. |
| InvalidCastException | Il valore dell'attributo è `null`, ma il tipo richiesto è un tipo valore. |
| FormatException | Conversione fallita perché il valore è in formato errato. |
| OverflowException | Conversione fallita a causa di overflow. |

## Osservazioni

Questo metodo converte automaticamente il valore al tipo richiesto nel parametro di tipo generico.

### Vedi anche

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


