---
title: "Classe Feature"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Classe Aspose.Gis.Feature. Una caratteristica geografica composta da una geometria e attributi definiti dall'utente"
type: docs
weight: 1620
url: /it/net/aspose.gis/feature/
---
## Feature class

Una feature geografica composta da una geometria e attributi definiti dall'utente.

```csharp
public class Feature
```

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [Geometry](../../aspose.gis/feature/geometry/) { get; set; } | Ottiene o imposta la geometria della caratteristica. Non può essere `null`, usa [`Null`](../../aspose.gis.geometries/geometry/null/) per indicare una geometria mancante. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| [CopyValues](../../aspose.gis/feature/copyvalues/)(Feature) | Copia i valori degli attributi da un'altra caratteristica. |
| [GetValue](../../aspose.gis/feature/getvalue/#getvalue)(string) | Ottiene il valore di un attributo. |
| [GetValue&lt;T&gt;](../../aspose.gis/feature/getvalue/#getvalue_1)(string) | Ottiene il valore di un attributo. |
| [GetValueOrDefault](../../aspose.gis/feature/getvalueordefault/#getvalueordefault)(string, object) | Ottiene il valore di un attributo, o [`DefaultValue`](../featureattribute/defaultvalue/) se il valore non è impostato o è `null`. |
| [GetValueOrDefault&lt;T&gt;](../../aspose.gis/feature/getvalueordefault/#getvalueordefault_1)(string) | Ottiene il valore di un attributo, o [`DefaultValue`](../featureattribute/defaultvalue/) se il valore non è impostato o è `null`. |
| [GetValueOrDefault&lt;T&gt;](../../aspose.gis/feature/getvalueordefault/#getvalueordefault_2)(string, object) | Ottiene il valore di un attributo, o [`DefaultValue`](../featureattribute/defaultvalue/) se il valore non è impostato o è `null`. |
| [GetValues](../../aspose.gis/feature/getvalues/)(object[], object) | Restituisce i valori di tutti gli attributi in un array. |
| [GetValuesDump](../../aspose.gis/feature/getvaluesdump/)(object) | Restituisce i valori di tutti gli attributi in un array. Considera di usare il metodo [`GetValues`](./getvalues/) per evitare ulteriori allocazioni di memoria. |
| [GetValuesList&lt;T&gt;](../../aspose.gis/feature/getvalueslist/)(string, string, int) | Ottiene i valori di una sequenza di attributi come elenco. |
| [IsValueNull](../../aspose.gis/feature/isvaluenull/)(string) | Determina se l'attributo specificato è stato esplicitamente impostato a valore `null`. |
| [IsValueSet](../../aspose.gis/feature/isvalueset/)(string) | Verifica se il valore dell'attributo è impostato in questa caratteristica. |
| [SetValue&lt;T&gt;](../../aspose.gis/feature/setvalue/)(string, T) | Imposta un nuovo valore per un attributo. |
| [SetValueNull](../../aspose.gis/feature/setvaluenull/)(string) | Imposta il valore dell'attributo a `null`. |
| [SetValues](../../aspose.gis/feature/setvalues/)(object[]) | Imposta nuovi valori per tutti gli attributi. Considera anche di usare il metodo [`CopyValues`](./copyvalues/) per semplificare l'impostazione dei valori in una sola chiamata. |
| [UnsetValue](../../aspose.gis/feature/unsetvalue/)(string) | Rimuove il valore dell'attributo da questa caratteristica. |

### Vedi anche

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


