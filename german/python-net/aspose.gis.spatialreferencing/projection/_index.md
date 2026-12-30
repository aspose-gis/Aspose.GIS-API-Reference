---
title: "Projection Klasse"
type: docs
weight: 170
url: /de/python-net/aspose.gis.spatialreferencing/projection/
---

**Summary:** Represents a projection method with parameters, that transforms (longitude, latitude) to (x, y).

**Module:** [aspose.gis.spatialreferencing](/psd/python-net/aspose.gis.spatialreferencing/)

**Full Name:** aspose.gis.spatialreferencing.Projection

**Inheritance:** IdentifiableObject

**Aspose.PSD Version:** 25.9.0

## **Properties**
| **Name** | **Type** | **Access** | **Beschreibung** |
| :- | :- | :- | :- |
| angular_parameters_unit | [Unit](/psd/python-net/aspose.gis.spatialreferencing/unit) | r | Einheit, die für Winkelparameter verwendet wird. |
| epsg_code | int | r | Wenn der Bezeichner dieses Objekts ein EPSG‑Bezeichner ist – wird sein Code zurückgegeben. Andernfalls wird -1 zurückgegeben. |
| identifier | [Identifier](/psd/python-net/aspose.gis.spatialreferencing/identifier) | r | Bezeichner dieses identifizierbaren Objekts. |
| linear_parameters_unit | [Unit](/psd/python-net/aspose.gis.spatialreferencing/unit) | r | Einheit, die für lineare Parameter verwendet wird. |
| name | string | r | Name dieses Objekts. |
| parameters_names | System.Collections.Generic.IList<string> | r | Ruft eine aufzählbare Sammlung von Parameternamen ab, die dieser Projektion übergeben wurden. |
## **Methods**
| **Name** | **Beschreibung** |
| :- | :- |
| [get_parameter_value(name, type)](#get_parameter_value_name_type_1) | Ruft den Parameter mit dem angegebenen Namen dieser Projektion ab. |
| [is_equivalent(other)](#is_equivalent_other_2) | Bestimmt, ob zwei Projektionen äquivalent sind. Äquivalente Projektionen bilden (Länge, Breite) zu (x, y) in der<br/>            gleichen Weise ab. |
| [try_get_parameter_value(name, type)](#try_get_parameter_value_name_type_3) | Ruft den Parameter mit dem angegebenen Namen dieser Projektion ab. Wenn ein solcher Parameter nicht existiert, wird <see langword=\"null\" /> zurückgegeben. |


### Method: get_parameter_value(name, type) {#get_parameter_value_name_type_1}


```
 get_parameter_value(name, type) 
```

Ruft den Parameter mit dem angegebenen Namen dieser Projektion ab.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| name | string | Name des Parameters. |
