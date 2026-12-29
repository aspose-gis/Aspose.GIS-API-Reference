---
title: "क्लास Metered"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Aspose.Gis.Metered क्लास। मीटर कुंजी सेट करने के लिए मेथड्स प्रदान करता है"
type: docs
weight: 3420
url: /hi/net/aspose.gis/metered/
---
## Metered class

मीटर की कुंजी सेट करने के लिए मेथड्स प्रदान करता है।

```csharp
public class Metered
```

## विधियाँ

| नाम | विवरण |
| --- | --- |
| static [GetConsumptionCredit](../../aspose.gis/metered/getconsumptioncredit/)() | उपभोग क्रेडिट प्राप्त करता है |
| static [GetConsumptionQuantity](../../aspose.gis/metered/getconsumptionquantity/)() | उपभोग फ़ाइल आकार प्राप्त करता है |
| static [ResetMeteredKey](../../aspose.gis/metered/resetmeteredkey/)() | पहले सेट की गई लाइसेंस को हटाता है |
| static [SetMeteredKey](../../aspose.gis/metered/setmeteredkey/)(string, string) | मीटर सार्वजनिक और निजी कुंजी सेट करता है |

## उदाहरण

इस उदाहरण में, मीटर सार्वजनिक और निजी कुंजी सेट करने का प्रयास किया जाएगा

```csharp
[C#]

Metered.SetMeteredKey("PublicKey", "PrivateKey");


[Visual Basic]

Metered.SetMeteredKey("PublicKey", "PrivateKey")
```

घटक जार फ़ाइल:

```csharp
Metered.setMeteredKey("PublicKey", "PrivateKey");
```

### साथ ही देखें

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


