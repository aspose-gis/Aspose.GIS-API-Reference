---
title: "License.SetLicense"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "License methode. Licentieert het component."
type: docs
weight: 20
url: /nl/net/aspose.gis/license/setlicense/
---
## SetLicense(string) {#setlicense_1}

Licentieert het component.

```csharp
public void SetLicense(string licenseName)
```

## Opmerkingen

Probeert de licentie te vinden op de volgende locaties:

1. Expliciet pad.

2. De map die de Aspose component-assembly bevat.

3. De map die de assembly van de aanroepende client bevat.

4. De map die de entry (startup) assembly bevat.

5. Een ingebedde resource in de assembly van de aanroepende client.

**Note:**On the .NET Compact Framework, tries to find the license only in these locations:

1. Expliciet pad.

2. Een ingebedde resource in de assembly van de aanroepende client.

2. De map die het Aspose component JAR-bestand bevat.

3. De map die het JAR-bestand van de aanroepende client bevat.

## Voorbeelden

In dit voorbeeld wordt geprobeerd een licentiebestand met de naam MyLicense.lic te vinden in de map die het component bevat, in de map die de aanroepende assembly bevat, in de map van de entry-assembly en vervolgens in de ingebedde bronnen van de aanroepende assembly.

```csharp
[C#]

License license = new License();
license.SetLicense("MyLicense.lic");


[Visual Basic]

Dim license As License = New License
license.SetLicense("MyLicense.lic")
```

het component‑jar‑bestand:

```csharp
License license = new License();
license.setLicense("MyLicense.lic");
```

Kan een volledige of korte bestandsnaam of de naam van een ingebedde resource zijn. Gebruik een lege string om over te schakelen naar evaluatiemodus.

### Zie ook

* class [License](../)
* namespace [Aspose.Gis](../../license/)
* assembly [Aspose.GIS](../../../)

---

## SetLicense(Stream) {#setlicense}

Licentieert het component.

```csharp
public void SetLicense(Stream stream)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| stroom | Stroom | Een stream die de licentie bevat. |

## Opmerkingen

Gebruik deze methode om een licentie uit een stream te laden.

## Voorbeelden

```csharp
[C#]

License license = new License();
license.SetLicense(myStream);


[Visual Basic]

Dim license as License = new License
license.SetLicense(myStream)

License license = new License();
license.setLicense(myStream);
```

### Zie ook

* class [License](../)
* namespace [Aspose.Gis](../../license/)
* assembly [Aspose.GIS](../../../)


