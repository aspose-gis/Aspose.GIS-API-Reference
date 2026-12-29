---
title: "VectorLayer.CopyAttributes"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo VectorLayer. Copia gli attributi di un altro VectorLayer in questo"
type: docs
weight: 110
url: /it/net/aspose.gis/vectorlayer/copyattributes/
---
## CopyAttributes(FeaturesSequence) {#copyattributes}

Copia gli attributi di un altro [`VectorLayer`](../) in questo.

```csharp
public void CopyAttributes(FeaturesSequence featuresSequence)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | La sequenza di feature da cui copiare gli attributi. |

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | Il layer di input è `null`. |

### Vedi anche

* class [FeaturesSequence](../../featuressequence/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## CopyAttributes(FeaturesSequence, IAttributesConverter) {#copyattributes_1}

Copia gli attributi di un altro [`VectorLayer`](../) in questo.

```csharp
public void CopyAttributes(FeaturesSequence featuresSequence, IAttributesConverter converter)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | La sequenza di feature da cui copiare gli attributi. |
| converter | IAttributesConverter | Un'istanza di un [`IAttributesConverter`](../../iattributesconverter/) personalizzato che elaborerà gli attributi uno per uno. |

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | Il layer di input è `null`. |

### Vedi anche

* class [FeaturesSequence](../../featuressequence/)
* interface [IAttributesConverter](../../iattributesconverter/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


