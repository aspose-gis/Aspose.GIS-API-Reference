---
title: "TopoJsonOptions.DefaultObjectName"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "TopoJsonOptions प्रॉपर्टी। वह ऑब्जेक्ट का नाम जहाँ फीचर डिफ़ॉल्ट रूप से रखे जाते हैं।"
type: docs
weight: 20
url: /hi/net/aspose.gis.formats.topojson/topojsonoptions/defaultobjectname/
---
## TopoJsonOptions.DefaultObjectName property

डिफ़ॉल्ट रूप से जहाँ फीचर्स रखे जाते हैं, उस ऑब्जेक्ट का नाम।

```csharp
public string DefaultObjectName { get; set; }
```

## टिप्पणियाँ

यह लिखने का विकल्प है - यह पढ़ने को प्रभावित नहीं करता। TopoJSON किसी भी संख्या में नामित ऑब्जेक्ट्स रख सकता है। प्रत्येक ऐसे ऑब्जेक्ट में कई फीचर हो सकते हैं। यह निर्दिष्ट करने के लिए कि आपके फीचर को किस ऑब्जेक्ट में रखा जाए, [`ObjectNameAttribute`](../objectnameattribute/) प्रॉपर्टी का उपयोग करें। यदि नाम वाले एट्रिब्यूट [`ObjectNameAttribute`](../objectnameattribute/) `null` है या कुछ फीचर के लिए सेट नहीं है, तो यह फीचर `DefaultObjectName` नाम वाले ऑब्जेक्ट में जोड़ा जाता है। यदि नाम वाले एट्रिब्यूट [`ObjectNameAttribute`](../objectnameattribute/) [`Attributes`](../../../aspose.gis/vectorlayer/attributes/) संग्रह में मौजूद नहीं है, तो सभी फीचर [`ObjectNameAttribute`](../objectnameattribute/) नाम वाले ऑब्जेक्ट में रखे जाते हैं। डिफ़ॉल्ट मान "unnamed" है।

### साथ ही देखें

* class [TopoJsonOptions](../)
* namespace [Aspose.Gis.Formats.TopoJson](../../topojsonoptions/)
* assembly [Aspose.GIS](../../../)


