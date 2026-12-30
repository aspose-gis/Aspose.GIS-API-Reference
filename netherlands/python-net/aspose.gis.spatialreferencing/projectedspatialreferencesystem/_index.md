---
title: "ProjectedSpatialReferenceSystem Klasse"
type: docs
weight: 150
url: /nl/python-net/aspose.gis.spatialreferencing/projectedspatialreferencesystem/
---

**Summary:** Projected SRS is a result of application a projection to geographic SRS.<br/>            A projected SRS can be two dimensional or three dimensional.<br/>            If projected SRS is three dimensional, then it is actually a compound SRS of two dimensional projected SRS and one dimensional vertical SRS.

**Module:** [aspose.gis.spatialreferencing](/psd/python-net/aspose.gis.spatialreferencing/)

**Full Name:** aspose.gis.spatialreferencing.ProjectedSpatialReferenceSystem

**Inheritance:** SpatialReferenceSystem

**Aspose.PSD Version:** 25.9.0

## **Properties**
| **Name** | **Type** | **Access** | **Beschrijving** |
| :- | :- | :- | :- |
| angular_unit | [Unit](/psd/python-net/aspose.gis.spatialreferencing/unit) | r | Eenheid die wordt gebruikt voor hoekwaarden in dit SRS en voor hoekparameters van [ProjectedSpatialReferenceSystem.projection](/psd/python-net/aspose.gis.spatialreferencing/projectedspatialreferencesystem/).<br/>            Komt overeen met de hoekeenheid van [ProjectedSpatialReferenceSystem.base](/psd/python-net/aspose.gis.spatialreferencing/projectedspatialreferencesystem/). |
| as_compound | [CompoundSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/compoundspatialreferencesystem) | r | Retourneert dit SRS geconverteerd naar [CompoundSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/compoundspatialreferencesystem/).<br/>            Gebruik [SpatialReferenceSystem.is_compound](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/) om te achterhalen of conversie mogelijk is. |
| as_geocentric | [GeocentricSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/geocentricspatialreferencesystem) | r | Retourneert dit SRS geconverteerd naar [GeocentricSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/geocentricspatialreferencesystem/).<br/>            Gebruik [SpatialReferenceSystem.type](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/) om te achterhalen of conversie mogelijk is. |
| as_geographic | [GeographicSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/geographicspatialreferencesystem) | r | Retourneert dit SRS geconverteerd naar [GeographicSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/geographicspatialreferencesystem/).<br/>            Gebruik [SpatialReferenceSystem.type](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/) om te achterhalen of conversie mogelijk is. |
| as_local | [LocalSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/localspatialreferencesystem) | r | Retourneert dit SRS geconverteerd naar [LocalSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/localspatialreferencesystem/).<br/>            Gebruik [SpatialReferenceSystem.type](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/) om te achterhalen of conversie mogelijk is. |
| as_projected | [ProjectedSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/projectedspatialreferencesystem) | r | Retourneer dit. |
| as_vertical | [VerticalSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/verticalspatialreferencesystem) | r | Retourneert dit SRS geconverteerd naar [VerticalSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/verticalspatialreferencesystem/).<br/>            Gebruik [SpatialReferenceSystem.type](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/) om te achterhalen of conversie mogelijk is. |
| axises_order | [ProjectedAxisesOrder](/psd/python-net/aspose.gis.spatialreferencing/projectedaxisesorder) | r | Volgorde van assen in dit SRS.<br/>            Als dit SRS niet geldig is en verkeerde asrichtingen heeft, wordt [ProjectedAxisesOrder.INVALID](/psd/python-net/aspose.gis.spatialreferencing/projectedaxisesorder/) geretourneerd. |
| base | [GeographicSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/geographicspatialreferencesystem) | r | Geografisch SRS waartoe [ProjectedSpatialReferenceSystem.projection](/psd/python-net/aspose.gis.spatialreferencing/projectedspatialreferencesystem/) is toegepast om dit SRS te verkrijgen. |
| dimensions_count | int | r | Retourneert het aantal dimensies in dit SRS. Voor een geprojecteerd SRS kan dit zijn:<br/>            twee - als dit een enkel geprojecteerd SRS is.<br/>            drie - als dit een samengesteld SRS is, dat bestaat uit een enkel, tweedimensionaal, geprojecteerd SRS en een verticaal SRS, dat een derde dimensie toevoegt. |
| epsg_code | int | r | Als de identifier van dit object een EPSG-identificatie is - retourneer de code. Anders - retourneer -1. |
| etrs89 [static] | [GeographicSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/geographicspatialreferencesystem) | r | ETRS 89 (EPSG:4258) ruimtelijk referentiesysteem. |
| etrs_89_lambert_azimuthal_equal_area [static] | [ProjectedSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/projectedspatialreferencesystem) | r | ETRS 89 / ETRS Lambert Azimuthal Equal Area (EPSG:3035) ruimtelijk referentiesysteem. |
| etrs_89_lambert_conformal_conic [static] | [ProjectedSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/projectedspatialreferencesystem) | r | ETRS 89 / Lambert Conformal Conic (EPSG:3034) ruimtelijk referentiesysteem. |
| geographic_datum | [GeographicDatum](/psd/python-net/aspose.gis.spatialreferencing/geographicdatum) | r | Retourneert het geografisch datum van dit SRS. |
| has_geographic_datum | bool | r | Retourneert true, aangezien een geprojecteerd SRS altijd een primaire meridiaan heeft. |
| has_prime_meridian | bool | r | Retourneert true, aangezien een geprojecteerd SRS altijd een primaire meridiaan heeft. |
| identifier | [Identifier](/psd/python-net/aspose.gis.spatialreferencing/identifier) | r | Identifier van dit identificeerbare object. |
| is_compound | bool | r | Retourneert of dit SRS samengesteld is (een samenvoeging van twee SRS).<br/>            De volgende combinaties van SRS in een samengesteld SRS worden als geldig beschouwd:<br/>            Geografisch SRS + Verticaal SRS, in dit geval zal het type van het samengestelde SRS [SpatialReferenceSystemType.GEOGRAPHIC](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystemtype/) zijn.<br/>            Geprojecteerd SRS + Verticaal SRS, in dit geval zal het type van het samengestelde SRS [SpatialReferenceSystemType.PROJECTED](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystemtype/) zijn.<br/>            Als de combinatie van SRS's verschilt, zal het type van het samengestelde SRS [SpatialReferenceSystemType.UNKNOWN](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystemtype/) zijn. |
| is_single | bool | r | Retourneert of dit SRS enkel is (geen samenvoeging van twee SRS). |
| is_valid | bool | r | Hetzelfde als <see cref=\"M:Aspose.Gis.SpatialReferencing.SpatialReferenceSystem.Validate(string@)\" />, maar retourneert geen foutmelding. |
| linear_unit | [Unit](/psd/python-net/aspose.gis.spatialreferencing/unit) | r | Eenheid die wordt gebruikt voor lineaire afmetingen in dit SRS en voor lineaire parameters van [ProjectedSpatialReferenceSystem.projection](/psd/python-net/aspose.gis.spatialreferencing/projectedspatialreferencesystem/). |
| nad83 [static] | [GeographicSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/geographicspatialreferencesystem) | r | NAD 83 (EPSG:4269) ruimtelijk referentiesysteem. |
| naam | string | r | Naam van dit object. |
| osgb36 [static] | [GeographicSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/geographicspatialreferencesystem) | r | OSGB 36 (EPSG:4277) ruimtelijk referentiesysteem. |
| osgb_36_british_national_grid [static] | [ProjectedSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/projectedspatialreferencesystem) | r | OSGB 36 / British National Grid (EPSG:27700) ruimtelijk referentiesysteem. |
| prime_meridian | [PrimeMeridian](/psd/python-net/aspose.gis.spatialreferencing/primemeridian) | r | Retourneert de primaire meridiaan van dit SRS. |
| projection | [Projection](/psd/python-net/aspose.gis.spatialreferencing/projection) | r | Projectie die is toegepast op [ProjectedSpatialReferenceSystem.base](/psd/python-net/aspose.gis.spatialreferencing/projectedspatialreferencesystem/) om dit SRS te verkrijgen. |
| type | [SpatialReferenceSystemType](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystemtype) | r | Retourneert [SpatialReferenceSystemType.PROJECTED](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystemtype/). |
| web_mercator [static] | [ProjectedSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/projectedspatialreferencesystem) | r | Web Mercator (EPSG:3857) ruimtelijk referentiesysteem. |
| wgs72 [static] | [GeographicSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/geographicspatialreferencesystem) | r | WGS 72 (EPSG:4322) ruimtelijk referentiesysteem. |
| wgs84 [static] | [GeographicSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/geographicspatialreferencesystem) | r | WGS 84 (EPSG:4326) ruimtelijk referentiesysteem. |
## **Methods**
| **Name** | **Beschrijving** |
| :- | :- |
| [create_compound(name, head, tail, identifier)](#create_compound_name_head_tail_identifier_1) | Maak een samengesteld SRS. |
| [create_from_epsg(epsg)](#create_from_epsg_epsg_2) | Maak een ruimtelijk referentiesysteem gebaseerd op de opgegeven EPSG-code. |
| [create_from_wkt(wkt)](#create_from_wkt_wkt_3) | Maakt een nieuw <c>SpatialReferenceSystem</c> aan op basis van een WKT (Well-Known Text)-string. |
| [create_geocentric(parameters, identifier)](#create_geocentric_parameters_identifier_4) | Maak een geocentrisch SRS van aangepaste parameters. |
| [create_geographic(parameters, identifier)](#create_geographic_parameters_identifier_5) | Maak een geografisch SRS van aangepaste parameters. |
| [create_local(name, datum, unit, axises, identifier)](#create_local_name_datum_unit_axises_identifier_6) | Maak een lokaal Spatial Reference System. |
| [create_projected(parameters, identifier)](#create_projected_parameters_identifier_7) | Maak een geprojecteerd SRS van aangepaste parameters. |
| [create_transformation_to(target_srs)](#create_transformation_to_target_srs_8) | Maakt een transformatie van dit <c>SpatialReferenceSystem</c> naar een ander <c>SpatialReferenceSystem</c>. |
| [create_vertical(name, vertical_datum, vertical_unit, vertical_axis, identifier)](#create_vertical_name_vertical_datum_vertical_unit_vertical_axis_identifier_9) | Maak een verticaal SRS. |
| [export_to_wkt()](#export_to_wkt__10) | Retourneert de weergave van dit SRS als WKT-string.<br/>            De resulterende WKT-string zal voldoen aan de OGC 01-009-specificatie, meestal genaamd "WKT1". |
| [get_axis(dimension)](#get_axis_dimension_11) | Haal [Axis](/psd/python-net/aspose.gis.spatialreferencing/axis/) op die de dimensie beschrijft. |
| [get_unit(dimension)](#get_unit_dimension_12) | Haal [Unit](/psd/python-net/aspose.gis.spatialreferencing/unit/) van de dimensie op. |
| [is_equivalent(other)](#is_equivalent_other_13) | Detecteert of dit SRS equivalent is aan een ander SRS. [SpatialReferenceSystem.is_equivalent(srs1, srs2)](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/). |
| [is_equivalent(srs1, srs2)](#is_equivalent_srs1_srs2_14) | Bepaalt of twee SRS equivalent zijn.<br/>            Dezelfde coördinaten van equivalente SRS komen overeen met dezelfde plaats op aarde.<br/>            Sommige parameters van equivalente SRS kunnen verschillend zijn, bijvoorbeeld [IdentifiableObject.name](/psd/python-net/aspose.gis.spatialreferencing/identifiableobject/). |
| [try_create_from_epsg(epsg, value)](#try_create_from_epsg_epsg_value_15) | Maak een ruimtelijk referentiesysteem gebaseerd op de opgegeven EPSG-code. |
| [try_create_from_wkt(wkt, value)](#try_create_from_wkt_wkt_value_16) | Maakt een nieuw <c>SpatialReferenceSystem</c> aan op basis van een WKT (Well-Known Text)-string. |
| [try_create_transformation_to(target_srs, value)](#try_create_transformation_to_target_srs_value_17) | Maakt een transformatie van dit <c>SpatialReferenceSystem</c> naar een ander <c>SpatialReferenceSystem</c>. |
| [validate(error_message)](#validate_error_message_18) | Bepaal of dit SRS geldig is. |


### Method: create_compound(name, head, tail, identifier)  [static] {#create_compound_name_head_tail_identifier_1}


```
 create_compound(name, head, tail, identifier) 
```

Maak een samengesteld SRS.

**Parameters:**

| Parameter | Type | Beschrijving |
| :- | :- | :- |
| naam | string | Naam van het nieuwe SRS. |
| head | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem) | Hoofd-SRS van het nieuwe SRS. |
| tail | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem) | Staart-SRS van het nieuwe SRS. |
| identifier | [Identifier](/psd/python-net/aspose.gis.spatialreferencing/identifier) | Identifier die aan het SRS wordt gekoppeld. Het koppelen van een Identifier wijzigt geen andere SRS-parameters.<br/>            Het is aan jou om de consistentie van de identifier en de SRS-parameters te waarborgen. |

**Returns**

| Type | Beschrijving |
| :- | :- |
| [CompoundSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/compoundspatialreferencesystem) | Nieuw samengesteld SRS. |


### Method: create_from_epsg(epsg)  [static] {#create_from_epsg_epsg_2}


```
 create_from_epsg(epsg) 
```

Maak een ruimtelijk referentiesysteem gebaseerd op de opgegeven EPSG-code.

**Parameters:**

| Parameter | Type | Beschrijving |
| :- | :- | :- |
| epsg | int | EPSG-code van het spatial reference system. |

**Returns**

| Type | Beschrijving |
| :- | :- |
| [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem) | Een nieuw spatial reference system met de opgegeven EPSG-code. |


### Method: create_from_wkt(wkt)  [static] {#create_from_wkt_wkt_3}


```
 create_from_wkt(wkt) 
```

Maakt een nieuw <c>SpatialReferenceSystem</c> aan op basis van een WKT (Well-Known Text)-string.

**Parameters:**

| Parameter | Type | Beschrijving |
| :- | :- | :- |
| wkt | string | WKT-string. |

**Returns**

| Type | Beschrijving |
| :- | :- |
| [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem) | Nieuw <c>SpatialReferenceSystem</c>. |


### Method: create_geocentric(parameters, identifier)  [static] {#create_geocentric_parameters_identifier_4}


```
 create_geocentric(parameters, identifier) 
```

Maak een geocentrisch SRS van aangepaste parameters.

**Parameters:**

| Parameter | Type | Beschrijving |
| :- | :- | :- |
| parameters | [GeocentricSpatialReferenceSystemParameters](/psd/python-net/aspose.gis.spatialreferencing/geocentricspatialreferencesystemparameters) | Parameters om van te maken. |
| identifier | [Identifier](/psd/python-net/aspose.gis.spatialreferencing/identifier) | Identifier die aan het SRS wordt gekoppeld. Het koppelen van een Identifier wijzigt geen andere SRS-parameters.<br/>            Het is aan jou om de consistentie van de identifier en de SRS-parameters te waarborgen. |

**Returns**

| Type | Beschrijving |
| :- | :- |
| [GeocentricSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/geocentricspatialreferencesystem) | Nieuw geocentrisch SRS. |


### Method: create_geographic(parameters, identifier)  [static] {#create_geographic_parameters_identifier_5}


```
 create_geographic(parameters, identifier) 
```

Maak een geografisch SRS van aangepaste parameters.

**Parameters:**

| Parameter | Type | Beschrijving |
| :- | :- | :- |
| parameters | [GeographicSpatialReferenceSystemParameters](/psd/python-net/aspose.gis.spatialreferencing/geographicspatialreferencesystemparameters) | Parameters om van te maken. |
| identifier | [Identifier](/psd/python-net/aspose.gis.spatialreferencing/identifier) | Identifier die aan het SRS wordt gekoppeld. Het koppelen van een Identifier wijzigt geen andere SRS-parameters.<br/>            Het is aan jou om de consistentie van de identifier en de SRS-parameters te waarborgen. |

**Returns**

| Type | Beschrijving |
| :- | :- |
| [GeographicSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/geographicspatialreferencesystem) | Nieuwe geografische SRS. |


### Method: create_local(name, datum, unit, axises, identifier)  [static] {#create_local_name_datum_unit_axises_identifier_6}


```
 create_local(name, datum, unit, axises, identifier) 
```

Maak een lokaal Spatial Reference System.

**Parameters:**

| Parameter | Type | Beschrijving |
| :- | :- | :- |
| naam | string | Naam van het ruimtelijk referentiesysteem. |
| datum | [LocalDatum](/psd/python-net/aspose.gis.spatialreferencing/localdatum) | Datum dat in de SRS wordt gebruikt. |
| unit | [Unit](/psd/python-net/aspose.gis.spatialreferencing/unit) | Eenheid die in de SRS wordt gebruikt. |
| assen | System.Collections.Generic.ICollection<Axis> | Assen die in de SRS worden gebruikt. Moet niet leeg zijn |
| identifier | [Identifier](/psd/python-net/aspose.gis.spatialreferencing/identifier) | Identifier die aan het SRS wordt gekoppeld. Het koppelen van een Identifier wijzigt geen andere SRS-parameters.<br/>            Het is aan jou om de consistentie van de identifier en de SRS-parameters te waarborgen. |

**Returns**

| Type | Beschrijving |
| :- | :- |
| [LocalSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/localspatialreferencesystem) | Nieuw lokaal ruimtelijk referentiesysteem. |


### Method: create_projected(parameters, identifier)  [static] {#create_projected_parameters_identifier_7}


```
 create_projected(parameters, identifier) 
```

Maak een geprojecteerd SRS van aangepaste parameters.

**Parameters:**

| Parameter | Type | Beschrijving |
| :- | :- | :- |
| parameters | [ProjectedSpatialReferenceSystemParameters](/psd/python-net/aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters) | Parameters om van te maken. |
| identifier | [Identifier](/psd/python-net/aspose.gis.spatialreferencing/identifier) | Identifier die aan het SRS wordt gekoppeld. Het koppelen van een Identifier wijzigt geen andere SRS-parameters.<br/>            Het is aan jou om de consistentie van de identifier en de SRS-parameters te waarborgen. |

**Returns**

| Type | Beschrijving |
| :- | :- |
| [ProjectedSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/projectedspatialreferencesystem) | Nieuw geprojecteerd SRS. |


### Method: create_transformation_to(target_srs) {#create_transformation_to_target_srs_8}


```
 create_transformation_to(target_srs) 
```

Maakt een transformatie van dit <c>SpatialReferenceSystem</c> naar een ander <c>SpatialReferenceSystem</c>.

**Parameters:**

| Parameter | Type | Beschrijving |
| :- | :- | :- |
| target_srs | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem) | Een andere <c>SpatialReferenceSystem</c>. |

**Returns**

| Type | Beschrijving |
| :- | :- |
| [SpatialReferenceSystemTransformation](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystemtransformation) | Transformatie van dit <c>SpatialReferenceSystem</c> naar een andere <c>SpatialReferenceSystem</c>. |


### Method: create_vertical(name, vertical_datum, vertical_unit, vertical_axis, identifier)  [static] {#create_vertical_name_vertical_datum_vertical_unit_vertical_axis_identifier_9}


```
 create_vertical(name, vertical_datum, vertical_unit, vertical_axis, identifier) 
```

Maak een verticaal SRS.

**Parameters:**

| Parameter | Type | Beschrijving |
| :- | :- | :- |
| naam | string | Naam van SRS. Indien <see langword="null" />. |
| vertical_datum | [VerticalDatum](/psd/python-net/aspose.gis.spatialreferencing/verticaldatum) | Datum dat in de SRS wordt gebruikt. |
| vertical_unit | [Unit](/psd/python-net/aspose.gis.spatialreferencing/unit) | Eenheid die in SRS wordt gebruikt. Indien <see langword="null" />, zal [Unit.meter](/psd/python-net/aspose.gis.spatialreferencing/unit/) worden gebruikt. |
| vertical_axis | [Axis](/psd/python-net/aspose.gis.spatialreferencing/axis) | As met de richting "up" of "down", die in SRS wordt gebruikt. Indien <see langword="null" />, wordt een as met de up-richting gebruikt. |
| identifier | [Identifier](/psd/python-net/aspose.gis.spatialreferencing/identifier) | Identifier die aan het SRS wordt gekoppeld. Het koppelen van een Identifier wijzigt geen andere SRS-parameters.<br/>            Het is aan jou om de consistentie van de identifier en de SRS-parameters te waarborgen. |

**Returns**

| Type | Beschrijving |
| :- | :- |
| [VerticalSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/verticalspatialreferencesystem) | Nieuw verticaal SRS. |


### Method: export_to_wkt() {#export_to_wkt__10}


```
 export_to_wkt() 
```

Retourneert de weergave van dit SRS als WKT-string.<br/>            De resulterende WKT-string zal voldoen aan de OGC 01-009-specificatie, meestal genaamd "WKT1".

**Returns**

| Type | Beschrijving |
| :- | :- |
| string | WKT-representatie van dit SRS. |


### Method: get_axis(dimension) {#get_axis_dimension_11}


```
 get_axis(dimension) 
```

Haal [Axis](/psd/python-net/aspose.gis.spatialreferencing/axis/) op die de dimensie beschrijft.

**Parameters:**

| Parameter | Type | Beschrijving |
| :- | :- | :- |
| dimensie | int | Aantal dimensies. |

**Returns**

| Type | Beschrijving |
| :- | :- |
| [Axis](/psd/python-net/aspose.gis.spatialreferencing/axis) | As die de dimensie beschrijft. |


### Method: get_unit(dimension) {#get_unit_dimension_12}


```
 get_unit(dimension) 
```

Haal [Unit](/psd/python-net/aspose.gis.spatialreferencing/unit/) van de dimensie op.

**Parameters:**

| Parameter | Type | Beschrijving |
| :- | :- | :- |
| dimensie | int | Aantal dimensies. |

**Returns**

| Type | Beschrijving |
| :- | :- |
| [Unit](/psd/python-net/aspose.gis.spatialreferencing/unit) | Eenheid van dimensie. |


### Method: is_equivalent(other) {#is_equivalent_other_13}


```
 is_equivalent(other) 
```

Detecteert of dit SRS equivalent is aan een ander SRS. [SpatialReferenceSystem.is_equivalent(srs1, srs2)](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/).

**Parameters:**

| Parameter | Type | Beschrijving |
| :- | :- | :- |
| other | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem) | Andere SRS. |

**Returns**

| Type | Beschrijving |
| :- | :- |
| bool | bool-waarde, die aangeeft of dit SRS gelijk is aan een andere SRS. |


### Method: is_equivalent(srs1, srs2)  [static] {#is_equivalent_srs1_srs2_14}


```
 is_equivalent(srs1, srs2) 
```

Bepaalt of twee SRS equivalent zijn.<br/>            Dezelfde coördinaten van equivalente SRS komen overeen met dezelfde plaats op aarde.<br/>            Sommige parameters van equivalente SRS kunnen verschillend zijn, bijvoorbeeld [IdentifiableObject.name](/psd/python-net/aspose.gis.spatialreferencing/identifiableobject/).

**Parameters:**

| Parameter | Type | Beschrijving |
| :- | :- | :- |
| srs1 | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem) | Eerste SRS. |
| srs2 | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem) | Tweede SRS. |

**Returns**

| Type | Beschrijving |
| :- | :- |
| bool | bool-waarde, die aangeeft of twee SRS gelijk zijn. |


### Method: try_create_from_epsg(epsg, value)  [static] {#try_create_from_epsg_epsg_value_15}


```
 try_create_from_epsg(epsg, value) 
```

Maak een ruimtelijk referentiesysteem gebaseerd op de opgegeven EPSG-code.

**Parameters:**

| Parameter | Type | Beschrijving |
| :- | :- | :- |
| epsg | int | EPSG-code van het spatial reference system. |
| value | [SpatialReferenceSystem[]](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem) | Wanneer deze methode <see langword=\"true\" /> retourneert, bevat een SRS met de opgegeven EPSG-code; anders,<br/>            bevat <see langword=\"null\" />. |

**Returns**

| Type | Beschrijving |
| :- | :- |
| bool | <see langword=\"true\" /> als de opgegeven EPSG-code bekend is en de SRS is aangemaakt; <see langword=\"false\" /> anders. |


### Method: try_create_from_wkt(wkt, value)  [static] {#try_create_from_wkt_wkt_value_16}


```
 try_create_from_wkt(wkt, value) 
```

Maakt een nieuw <c>SpatialReferenceSystem</c> aan op basis van een WKT (Well-Known Text)-string.

**Parameters:**

| Parameter | Type | Beschrijving |
| :- | :- | :- |
| wkt | string | WKT-string. |
| value | [SpatialReferenceSystem[]](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem) | Wanneer deze methode <see langword=\"true\" /> retourneert, bevat een SRS gemaakt van WKT; anders,<br/>            bevat <see langword=\"null\" />. |

**Returns**

| Type | Beschrijving |
| :- | :- |
| bool | <see langword=\"true\" /> als de SRS succesvol is aangemaakt; <see langword=\"false\" /> anders. |


### Method: try_create_transformation_to(target_srs, value) {#try_create_transformation_to_target_srs_value_17}


```
 try_create_transformation_to(target_srs, value) 
```

Maakt een transformatie van dit <c>SpatialReferenceSystem</c> naar een ander <c>SpatialReferenceSystem</c>.

**Parameters:**

| Parameter | Type | Beschrijving |
| :- | :- | :- |
| target_srs | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem) | Een andere <c>SpatialReferenceSystem</c>. |
| value | [SpatialReferenceSystemTransformation[]](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystemtransformation) | Wanneer deze methode <see langword=\"true\" /> retourneert, bevat een transformatie; anders, bevat <see langword=\"null\" />. |

**Returns**

| Type | Beschrijving |
| :- | :- |
| bool | Transformatie van dit <c>SpatialReferenceSystem</c> naar een andere <c>SpatialReferenceSystem</c>. |


### Method: validate(error_message) {#validate_error_message_18}


```
 validate(error_message) 
```

Bepaal of dit SRS geldig is.

**Parameters:**

| Parameter | Type | Beschrijving |
| :- | :- | :- |
| error_message | String | Als de methode <see langword=\"false\" /> retourneert, is dit de beschrijving van de ongeldigheid. |

**Returns**

| Type | Beschrijving |
| :- | :- |
| bool | <see langword=\"true\" /> als de SRS geldig is, <see langword=\"false\" /> anders. |


