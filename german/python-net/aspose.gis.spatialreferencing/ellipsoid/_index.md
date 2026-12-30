---
title: "Ellipsoid-Klasse"
type: docs
weight: 40
url: /de/python-net/aspose.gis.spatialreferencing/ellipsoid/
---

**Summary:** Ellipsoid represents an ellipsoid, which approximates earth.

**Module:** [aspose.gis.spatialreferencing](/psd/python-net/aspose.gis.spatialreferencing/)

**Full Name:** aspose.gis.spatialreferencing.Ellipsoid

**Inheritance:** IdentifiableObject

**Aspose.PSD Version:** 25.9.0

## **Constructors**
| **Name** | **Beschreibung** |
| :- | :- |
| [Ellipsoid(name, semi_major_axis, inverse_flattening, identifier)](#Ellipsoid_name_semi_major_axis_inverse_flattening_identifier_1) | Erstellt ein neues Ellipsoid. |
## **Properties**
| **Name** | **Type** | **Access** | **Beschreibung** |
| :- | :- | :- | :- |
| airy [static] | [Ellipsoid](/psd/python-net/aspose.gis.spatialreferencing/ellipsoid) | r | Airy-Ellipsoid. |
| epsg_code | int | r | Wenn der Bezeichner dieses Objekts ein EPSG‑Bezeichner ist – wird sein Code zurückgegeben. Andernfalls wird -1 zurückgegeben. |
| grs80 [static] | [Ellipsoid](/psd/python-net/aspose.gis.spatialreferencing/ellipsoid) | r | GRS‑1980‑Ellipsoid. |
| identifier | [Identifier](/psd/python-net/aspose.gis.spatialreferencing/identifier) | r | Bezeichner dieses identifizierbaren Objekts. |
| inverse_abflachung | double | r | Inverse Abflachung des Ellipsoids. 0, wenn es sich um eine Kugel handelt. |
| ist_kugel | bool | r | Ermittelt, ob dieses Ellipsoid eine Kugel ist. |
| ist_gültig | bool | r | Ermittelt, ob das Ellipsoid gültig ist: seine Halbachse ist größer als 0 und die inverse Abflachung ist positiv oder gleich 0. |
| name | string | r | Name dieses Objekts. |
| halb_hauptachse | double | r | Halbachse des Ellipsoids. |
| halb_nebenachse | double | r | Kleinere Halbachse des Ellipsoids. Gleich der Halbachse, wenn es sich um eine Kugel handelt. |
| wgs72 [static] | [Ellipsoid](/psd/python-net/aspose.gis.spatialreferencing/ellipsoid) | r | WGS‑72‑Ellipsoid. |
| wgs84 [static] | [Ellipsoid](/psd/python-net/aspose.gis.spatialreferencing/ellipsoid) | r | WGS‑84‑Ellipsoid. |
## **Methods**
| **Name** | **Beschreibung** |
| :- | :- |
| [is_equivalent(ellipsoid1, ellipsoid2)](#is_equivalent_ellipsoid1_ellipsoid2_1) | Bestimmt, ob zwei Ellipsoide gleichwertig sind.<br/>            Wenn Ellipsoid A gleichwertig zu Ellipsoid B ist, haben sie dieselbe Halbachse und inverse Abflachung. |
| [is_equivalent(other)](#is_equivalent_other_2) | Bestimmt, ob zwei Ellipsoide gleichwertig sind.<br/>            Wenn Ellipsoid A gleichwertig zu Ellipsoid B ist, haben sie dieselbe Halbachse und inverse Abflachung. |


### Constructor: Ellipsoid(name, semi_major_axis, inverse_flattening, identifier) {#Ellipsoid_name_semi_major_axis_inverse_flattening_identifier_1}


```
 Ellipsoid(name, semi_major_axis, inverse_flattening, identifier) 
```

Erstellt ein neues Ellipsoid.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| name | string | Name des Ellipsoids. |
| halb_hauptachse | double | Halbachse des Ellipsoids. |
| inverse_abflachung | double | Inverse Abflachung des Ellipsoids. Sollte 0 sein, um ein Sphäroid zu erzeugen. |
| identifier | [Identifier](/psd/python-net/aspose.gis.spatialreferencing/identifier) | Bezeichner des Ellipsoids. |

### Method: is_equivalent(ellipsoid1, ellipsoid2)  [static] {#is_equivalent_ellipsoid1_ellipsoid2_1}


```
 is_equivalent(ellipsoid1, ellipsoid2) 
```

Bestimmt, ob zwei Ellipsoide gleichwertig sind.<br/>            Wenn Ellipsoid A gleichwertig zu Ellipsoid B ist, haben sie dieselbe Halbachse und inverse Abflachung.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| ellipsoid1 | [Ellipsoid](/psd/python-net/aspose.gis.spatialreferencing/ellipsoid) | Erster Ellipsoid. |
| ellipsoid2 | [Ellipsoid](/psd/python-net/aspose.gis.spatialreferencing/ellipsoid) | Zweiter Ellipsoid. |

**Returns**

| Typ | Beschreibung |
| :- | :- |
| bool | bool-Wert, der angibt, ob zwei Ellipsoide gleichwertig sind. |


### Method: is_equivalent(other) {#is_equivalent_other_2}


```
 is_equivalent(other) 
```

Bestimmt, ob zwei Ellipsoide gleichwertig sind.<br/>            Wenn Ellipsoid A gleichwertig zu Ellipsoid B ist, haben sie dieselbe Halbachse und inverse Abflachung.

**Parameters:**

| Parameter | Typ | Beschreibung |
| :- | :- | :- |
| other | [Ellipsoid](/psd/python-net/aspose.gis.spatialreferencing/ellipsoid) | Anderer Ellipsoid. |

**Returns**

| Typ | Beschreibung |
| :- | :- |
| bool | bool-Wert, der angibt, ob zwei Ellipsoide gleichwertig sind. |


