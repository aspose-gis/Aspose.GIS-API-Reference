---
title: "License.License"
second_title: "Aspose.GIS för .NET API-referens"
description: "License-konstruktor. Initierar en ny instans av den här klassen"
type: docs
weight: 10
url: /sv/net/aspose.gis/license/license/
---
## License constructor

Initierar en ny instans av denna klass.

```csharp
public License()
```

## Exempel

I det här exemplet kommer ett försök att hitta en licensfil med namnet MyLicense.lic i mappen som innehåller komponenten, i mappen som innehåller den anropande samlingen, i mappen för startsamlingen och sedan i de inbäddade resurserna i den anropande samlingen.

```csharp
[C#]

License license = new License();
license.SetLicense("MyLicense.lic");


[Visual Basic]

Dim license As license = New license
License.SetLicense("MyLicense.lic")
```

komponentens jar-fil:

```csharp
License license = new License();
license.setLicense("MyLicense.lic");
```

### Se även

* class [License](../)
* namespace [Aspose.Gis](../../license/)
* assembly [Aspose.GIS](../../../)


