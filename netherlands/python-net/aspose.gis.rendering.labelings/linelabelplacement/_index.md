---
title: "LineLabelPlacement Class"
type: docs
weight: 40
url: /nl/python-net/aspose.gis.rendering.labelings/linelabelplacement/
---

**Summary:** Line label placement places labels along line.

**Module:** [aspose.gis.rendering.labelings](/psd/python-net/aspose.gis.rendering.labelings/)

**Full Name:** aspose.gis.rendering.labelings.LineLabelPlacement

**Inheritance:** LabelPlacement

**Aspose.PSD Version:** 25.9.0

## **Constructors**
| **Name** | **Beschrijving** |
| :- | :- |
| [LineLabelPlacement()](#LineLabelPlacement__1) | Maakt een nieuwe instantie aan. |
| [LineLabelPlacement(other)](#LineLabelPlacement_other_2) | Maakt een nieuwe instantie aan. |
## **Properties**
| **Name** | **Type** | **Access** | **Beschrijving** |
| :- | :- | :- | :- |
| alignment | [LineLabelAlignment](/psd/python-net/aspose.gis.rendering.labelings/linelabelalignment) | r/w | Specificeert hoe het label is uitgelijnd met het lineaire pad. Standaard is [LineLabelAlignment.PARALLEL](/psd/python-net/aspose.gis.rendering.labelings/linelabelalignment/). |
| max_angle_delta | double | r/w | Wanneer gebruikt met [LineLabelAlignment.CURVED](/psd/python-net/aspose.gis.rendering.labelings/linelabelalignment/) stelt het de maximale hoek in graden tussen twee<br/>            opeenvolgende tekens in een gebogen label in. Standaard is 25. |
| offset | [Measurement](/psd/python-net/aspose.gis.rendering/measurement) | r/w | De offset vanaf het lineaire pad.<br/>            Positieve waarden verschuiven naar links van de lijn, negatieve naar rechts. Standaard is 0. |
## **Methods**
| **Name** | **Beschrijving** |
| :- | :- |
| [clone()](#clone__1) | Kloont deze instantie. |


### Constructor: LineLabelPlacement() {#LineLabelPlacement__1}


```
 LineLabelPlacement() 
```

Maakt een nieuwe instantie aan.

### Constructor: LineLabelPlacement(other) {#LineLabelPlacement_other_2}


```
 LineLabelPlacement(other) 
```

Maakt een nieuwe instantie aan.

**Parameters:**

| Parameter | Type | Beschrijving |
| :- | :- | :- |
| other | [LineLabelPlacement](/psd/python-net/aspose.gis.rendering.labelings/linelabelplacement) | De andere [LineLabelPlacement](/psd/python-net/aspose.gis.rendering.labelings/linelabelplacement/) om gegevens van te kopiëren. |

### Method: clone() {#clone__1}


```
 clone() 
```

Kloont deze instantie.

**Returns**

| Type | Beschrijving |
| :- | :- |
| [LabelPlacement](/psd/python-net/aspose.gis.rendering.labelings/labelplacement) | Een kloon van deze instantie. |


