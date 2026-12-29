---
title: "Identifier.Epsg"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Identifier मेथड। नया Identifier बनाता है जो epsgCode कोड के साथ EPSG पहचानकर्ता को दर्शाता है।"
type: docs
weight: 20
url: /hi/net/aspose.gis.spatialreferencing/identifier/epsg/
---
## Identifier.Epsg method

एक नया Identifier बनाता है जो कोड *epsgCode* के साथ EPSG पहचानकर्ता को दर्शाता है।

```csharp
public static Identifier Epsg(int epsgCode)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| epsgCode | Int32 | Epsg कोड। |

### रिटर्न वैल्यू

नया पहचानकर्ता जिसमें [`AuthorityName`](../authorityname/) "EPSG" और [`AuthorityUniqueIdentifier`](../authorityuniqueidentifier/)*epsgCode* है। यदि *epsgCode* 0 से कम है - `null` लौटाएँ;

### साथ ही देखें

* class [Identifier](../)
* namespace [Aspose.Gis.SpatialReferencing](../../identifier/)
* assembly [Aspose.GIS](../../../)


