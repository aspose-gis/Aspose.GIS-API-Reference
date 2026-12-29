---
title: "VectorLayer.CopyAttributes"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "VectorLayer-Methode. Kopiert Attribute eines anderen VectorLayer in diesen."
type: docs
weight: 110
url: /de/net/aspose.gis/vectorlayer/copyattributes/
---
## CopyAttributes(FeaturesSequence) {#copyattributes}

Kopiert Attribute eines anderen [`VectorLayer`](../) in diesen.

```csharp
public void CopyAttributes(FeaturesSequence featuresSequence)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | Die Feature-Sequenz, aus der Attribute kopiert werden sollen. |

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Die Eingabelayer ist `null`. |

### Siehe auch

* class [FeaturesSequence](../../featuressequence/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## CopyAttributes(FeaturesSequence, IAttributesConverter) {#copyattributes_1}

Kopiert Attribute eines anderen [`VectorLayer`](../) in diesen.

```csharp
public void CopyAttributes(FeaturesSequence featuresSequence, IAttributesConverter converter)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | Die Feature-Sequenz, aus der Attribute kopiert werden sollen. |
| converter | IAttributesConverter | Eine Instanz des benutzerdefinierten [`IAttributesConverter`](../../iattributesconverter/), die die Attribute einzeln verarbeitet. |

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Die Eingabelayer ist `null`. |

### Siehe auch

* class [FeaturesSequence](../../featuressequence/)
* interface [IAttributesConverter](../../iattributesconverter/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


