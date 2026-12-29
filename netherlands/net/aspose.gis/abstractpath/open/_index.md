---
title: "AbstractPath.Open"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "AbstractPath‑methode. Opent deze AbstractPath als een bestand"
type: docs
weight: 120
url: /nl/net/aspose.gis/abstractpath/open/
---
## AbstractPath.Open method

Opent deze `AbstractPath` als een bestand.

```csharp
public abstract Stream Open(FileAccess access)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| toegang | FileAccess | Specificeert een subset van bewerkingen die op een Stream kunnen worden uitgevoerd. |

### Retourwaarde

Een Stream geopend met de opgegeven FileAccess.

## Opmerkingen

Als *access* de vlag Write heeft ingesteld en het bestand bestaat niet, moet een afgeleide klasse het aanmaken. Een `AbstractPath` kan meerdere keren worden geopend door `Aspose.GIS`. Dit is vereist om een bestand onafhankelijk met meerdere streams te lezen. Je moet het resultaat niet cachen, maar in plaats daarvan elke keer dat deze methode wordt aangeroepen een nieuwe Stream retourneren.

### Zie ook

* class [AbstractPath](../)
* namespace [Aspose.Gis](../../abstractpath/)
* assembly [Aspose.GIS](../../../)


